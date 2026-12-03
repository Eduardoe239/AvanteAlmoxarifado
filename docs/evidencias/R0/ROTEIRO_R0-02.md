# Roteiro R0-02 — Preparação do notebook-servidor

**Tarefa:** R0-02 (Volume 12) · **Decisões:** D-23 e sua nota de 03/12/2026 (Volume 00) · **Resultados:** `FICHA_NOTEBOOK_SERVIDOR.md` §6
**Status do roteiro:** revisto em 03/12/2026 (opção C da ficha §4); só é executado depois de aprovado pelo responsável. Substitui a versão de 24/11/2026 (reinstalação com Debian 13).

Este roteiro prepara o notebook **mantendo o Linux Mint 22.3** (base Ubuntu 24.04), sem reinstalar: remove o MVP de demonstração e o Docker, desliga a interface gráfica na inicialização, instala o SSH só por chave e faz a configuração mínima de servidor (tampa e suspensão, UTC, atualizações de segurança automáticas, firewall com reversão automática). Disco sem criptografia (ADR-012, sem TPM 2.0); o particionamento atual **não muda** e só é registrado. Ele **não** cobre o que pertence a outras tarefas: SMART completo, `ops/verificar-hardware.sh` e o termo de risco da criptografia (R0-04); PostgreSQL, zram e troca (R0-05); domínio, HTTPS, VPN e reserva de IP (R0-07); backup (R0-09).

---

## 0. Regras de execução (D-23)

| Regra | Detalhe |
|---|---|
| Quem faz os passos físicos | O responsável: BIOS, memtest, testes de tampa e de energia |
| Acesso do Claude Code | SSH **só por chave**, a partir do computador do responsável. A chave privada fica nesse computador e **nunca** entra no repositório |
| Confirmação | Todo comando `ssh` passa pela confirmação do responsável (regra "ask" do `.claude/settings.json`, que não muda) |
| `sudo` | **Só o responsável executa**, digitando a senha no próprio terminal ou no teclado do notebook. O Claude Code não recebe, não guarda e não automatiza a senha (o terminal dele não é interativo) |
| Remoções | `rm -rf` e `apt purge` são executados **só pelo responsável** (o `rm -rf` também é bloqueado para o Claude Code no `.claude/settings.json`) |
| Ordem | Primeiro só leitura. Comandos que alteram o sistema: só os deste roteiro, um por vez |
| Validade | Enquanto o notebook for homologação. Em produção (R1), SSH só em janela de manutenção, com autorização e backup comprovado (Volume 13 §7) |
| Evidências | Saídas resumidas na ficha, **sem** número de série, MAC, IP, nome de usuário real ou chave. O repositório é público |
| Parada | Qualquer resultado fora do esperado: parar, registrar e declarar HOLD |

Nas tabelas, `\|` aparece como `|` na visualização do GitHub; ao copiar do arquivo bruto, tirar a barra invertida.

Na coluna **Quem**: **R** = responsável; **C** = Claude Code por SSH, sem `sudo`.

**Marcadores usados abaixo** (preenchidos na hora, nunca no repositório): `<USUARIO>` (conta administradora já existente no Mint), `<IP_SERVIDOR>`, `<REDE_LOCAL>` (ex.: a rede /24 do roteador).

**Por que esta ordem:** o SSH (seção 4) vem antes da remoção do Docker e do desligamento da interface gráfica, para que exista acesso remoto antes de a tela gráfica sumir e para que o Claude Code faça as leituras.

---

## 1. Verificações iniciais (no Linux Mint, no teclado do notebook)

| # | Quem | Ação | Esperado / parada |
|---|---|---|---|
| 1.1 | R | Conferir se há arquivos de alguém no notebook (`/home/*`, área de trabalho, downloads), fora `~/almoxarifado-mvp` (tratado na seção 5). Se houver, copiar para fora e avisar o dono | **Ponto de parada:** só seguir com "nada a preservar" ou "cópia feita". O notebook vira servidor; arquivos pessoais de terceiros não ficam nele |
| 1.2 | R | Desligar, tirar da tomada e inspecionar a bateria: estufada, deformada ou empurrando a carcaça? | Estufada → **remover e não recarregar** (risco de incêndio); o notebook passa a rodar só na tomada |
| 1.3 | R | `sudo apt install smartmontools` | Instalado (fica; a R0-04 usa) |
| 1.4 | R | `lsblk -d -o NAME,ROTA,SIZE,MODEL` | Um disco de ≈ 1 TB com `ROTA=1` (rotacional). Anotar o nome (ex.: `sda`) |
| 1.5 | R | `sudo smartctl -H /dev/sdX` | `SMART overall-health self-assessment test result: PASSED`. Diferente disso → **parar e consultar o responsável** |
| 1.6 | R | `sudo smartctl -A /dev/sdX` | Anotar o valor bruto (RAW_VALUE) dos atributos 5, 9, 187, 197 e 198. Valor > 0 em 5, 187, 197 ou 198 → **parar e consultar o responsável**, que decide como seguir (não é descarte automático do notebook) |
| 1.7 | R | `sudo smartctl -t short /dev/sdX`, esperar ≈ 2 min, depois `sudo smartctl -l selftest /dev/sdX` | Linha `Short offline ... Completed without error`. Outro resultado → **parar e consultar o responsável** |
| 1.8 | R | Checagem de TPM (evidência para a R0-04 e a ADR-012): `ls /sys/class/tpm 2>/dev/null && cat /sys/class/tpm/tpm0/tpm_version_major 2>/dev/null \|\| echo "sem TPM"` | Registrar a saída: `sem TPM`, ou o conteúdo de `/sys/class/tpm` e a versão principal (`1` = TPM 1.2; `2` = TPM 2.0) |

Não colar a saída de `smartctl -i` nem `-a` inteira: elas contêm o número de série.

## 2. Teste de memória (pelo menu de boot do Mint)

| # | Quem | Ação | Esperado / parada |
|---|---|---|---|
| 2.1 | R | Conferir se o Mint tem a entrada do memtest: `grep -i memtest /boot/grub/grub.cfg` | Linha(s) `menuentry` com `Memory test` / `memtest86+`. **Sem saída** → parar e consultar o responsável (alternativas: instalar o pacote `memtest86+`, que cria a entrada, ou pendrive com a imagem oficial de memtest.org) |
| 2.2 | R | Reiniciar e abrir o menu do GRUB (se ele não aparecer: segurar **Shift** logo após a tela do fabricante, em boot Legacy, ou tocar **Esc** repetidamente, em boot UEFI). Escolher a entrada do memtest | Teste iniciado nos 8 GB. Se a entrada não iniciar (ex.: bloqueada pelo Secure Boot) → parar e registrar; não mudar a BIOS sem consultar |
| 2.3 | R | Deixar completar **pelo menos uma passada** (≈ 1–2 h) | `Pass: 1` com `Errors: 0`. Qualquer erro → **parar**: trocar o pente antes de seguir (Volume 04 §7) |

## 3. BIOS

Entrar pela tecla indicada na tela de inicialização. Registrar na ficha **o que existe** e o que foi alterado.

| # | Quem | Opção | Ação |
|---|---|---|---|
| 3.1 | R | Religamento automático ao voltar a energia (nomes comuns: "AC Power Recovery", "Power On AC", "Restore on AC Power Loss") | Ativar se existir. Se não existir, registrar: o RNF-06 passa a depender de nobreak (Volume 04 §8) |
| 3.2 | R | Virtualização (Intel VT-x / "Virtualization Technology") | Ativar se existir |
| 3.3 | R | Ordem de boot | Disco interno primeiro |
| 3.4 | R | Modo de boot (UEFI ou Legacy/BIOS) e Secure Boot | Só registrar; não mudar |

## 4. SSH só por chave

### 4.1 Rede e instalação (no teclado do notebook)

| # | Quem | Ação | Esperado / parada |
|---|---|---|---|
| 4.1.1 | R | Ligar o notebook **no cabo de rede**. `ip -4 -brief addr` | IP da interface cabeada (nome começando com `en`): `<IP_SERVIDOR>` e a rede `<REDE_LOCAL>` |
| 4.1.2 | R | `sudo apt update && sudo apt install openssh-server` | Instalado |
| 4.1.3 | R | `sudo systemctl enable --now ssh` | Sem erro |
| 4.1.4 | R | `systemctl is-active ssh` | `active` |
| 4.1.5 | R | `sudo ufw status` | `Status: inactive` (o Mint traz o `ufw` desligado). Se estiver `active`: **parar e consultar**, porque o firewall da seção 9 usa `nftables` direto e os dois não devem coexistir |

### 4.2 Chave e bloqueio de senha (no computador do responsável)

| # | Quem | Ação | Esperado |
|---|---|---|---|
| 4.2.1 | R | `ssh <USUARIO>@<IP_SERVIDOR>` (com senha, só desta vez) | Login funciona |
| 4.2.2 | R | `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_avante -C admin-avante` (com frase-senha) | Par de chaves criado. A privada **nunca** sai desse computador |
| 4.2.3 | R | Copiar só a chave pública: `cat ~/.ssh/id_ed25519_avante.pub \| ssh <USUARIO>@<IP_SERVIDOR> "umask 077; mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"` (no PowerShell do Windows: `type $env:USERPROFILE\.ssh\id_ed25519_avante.pub \| ssh ...` com o mesmo trecho entre aspas) | Sem erro |
| 4.2.4 | R | Acrescentar ao `~/.ssh/config` do computador do responsável: `Host avante-servidor` / `HostName <IP_SERVIDOR>` / `User <USUARIO>` / `IdentityFile ~/.ssh/id_ed25519_avante` / `IdentitiesOnly yes` | — |
| 4.2.5 | R | Em **nova** sessão: `ssh avante-servidor` | Entra sem pedir a senha da conta (só a frase-senha da chave, se não houver agente) |
| 4.2.6 | R | **Mantendo uma sessão aberta**, criar `/etc/ssh/sshd_config.d/10-avante.conf` com: `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitRootLogin no` (`sudo nano /etc/ssh/sshd_config.d/10-avante.conf`) | Arquivo com as 3 linhas |
| 4.2.7 | R | `sudo sshd -t` | Sem saída (configuração válida). Com erro → apagar o arquivo e parar |
| 4.2.8 | R | `sudo systemctl reload ssh` | Sem erro |
| 4.2.9 | R | Em **nova** sessão: `ssh avante-servidor` | Entra pela chave |
| 4.2.10 | R | `ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password avante-servidor` | Recusado: `Permission denied (publickey)` |
| 4.2.11 | R | `sudo sshd -T \| grep -E '^(passwordauthentication\|kbdinteractiveauthentication\|permitrootlogin) '` | `passwordauthentication no`, `kbdinteractiveauthentication no`, `permitrootlogin no` (o `10-` é lido antes de outros arquivos da pasta e vale a primeira definição) |

**Desfazer na mão** (no teclado do notebook): `sudo rm /etc/ssh/sshd_config.d/10-avante.conf && sudo systemctl reload ssh`. Remover o SSH inteiro: `sudo apt purge openssh-server`.

A partir daqui, os passos **C** são feitos pelo Claude Code com `ssh avante-servidor`.

## 5. Remoção do MVP de demonstração e do Docker

O MVP de demonstração em `~/almoxarifado-mvp` só tem dados de exemplo e não é o MVP em uso (que roda no computador do responsável, D-22 (5)). Remover cumpre a D-22 (5) e libera memória e disco. O código do MVP continua no GitHub (`main`); só cópias locais são apagadas.

Nos passos de leitura com `docker`: **C** se `id -nG` mostrar o grupo `docker`; senão, **R** com `sudo` na frente.

### 5.1 Leituras (nada muda)

| # | Quem | Comando | Esperado / parada |
|---|---|---|---|
| 5.1.1 | C | `dpkg -l \| grep -E '^ii +(docker\|containerd\|runc)'` e `ls /etc/apt/sources.list.d/` | Pacotes `docker.io`, `docker-compose-v2`, `containerd`, `runc` (do Ubuntu). Se aparecer `docker-ce` ou um repositório da Docker → **parar**: a remoção muda de pacotes |
| 5.1.2 | C | `docker ps -a --format '{{.Names}}\t{{.Image}}\t{{.Status}}'` | Só contêineres do MVP. Contêiner de outro projeto → **parar e consultar** |
| 5.1.3 | C | `docker volume ls` e `docker system df -v` | Lista de volumes e tamanhos. Anotar os nomes dos volumes do MVP (sem conteúdo) |
| 5.1.4 | C | `cd ~/almoxarifado-mvp && git status --short && git log -1 --format='%h %cd' --date=short` | Sem alterações locais. Alteração local (linhas em `git status`) → **parar**: o responsável decide se guarda antes |
| 5.1.5 | C | `ls ~/almoxarifado-mvp` (sem abrir `.env` nem arquivos de dados) | Estrutura de pastas registrada só como "conferida" |

### 5.2 Parar o MVP (reversível)

| # | Quem | Ação | Esperado |
|---|---|---|---|
| 5.2.1 | R | `cd ~/almoxarifado-mvp && sudo docker compose down` | Contêineres e rede removidos; **volumes preservados** |
| 5.2.2 | C | `docker ps -a` | Lista vazia |

**Desfazer:** `cd ~/almoxarifado-mvp && sudo docker compose up -d`.

### 5.3 Ponto de parada — confirmação dos dados

> **O Claude Code para aqui e pergunta ao responsável:** "Os volumes `<nomes de 5.1.3>` contêm só dados de exemplo e podem ser apagados?" Só segue com a resposta **"confirmado: só dados de exemplo"**. Daqui em diante a remoção é **irreversível** (não há backup desses volumes).

### 5.4 Remoção (irreversível, só depois de 5.3)

| # | Quem | Ação | Esperado / parada |
|---|---|---|---|
| 5.4.1 | R | `cd ~/almoxarifado-mvp && sudo docker compose down --volumes --rmi all` | Volumes e imagens do MVP removidos |
| 5.4.2 | R | `sudo systemctl disable --now docker.service docker.socket containerd.service` | Serviços parados e desabilitados |
| 5.4.3 | R | `sudo apt purge docker.io docker-compose-v2` | Pacotes removidos (o apt mostra a lista antes de confirmar) |
| 5.4.4 | R | `sudo apt autoremove --purge` | Remove dependências que ficaram sem uso (`containerd`, `runc`, `bridge-utils`, `pigz` etc.). **Ler a lista antes de confirmar:** algo que não seja do Docker ou kernel antigo → responder "n" e consultar |
| 5.4.5 | R | `sudo rm -rf /var/lib/docker /var/lib/containerd` | Sem erro |
| 5.4.6 | R | `ls -ld /home/<USUARIO>/almoxarifado-mvp` e depois `rm -rf /home/<USUARIO>/almoxarifado-mvp` (caminho completo, conferido antes). Se der "Permissão negada" (arquivos criados pelos contêineres), repetir com `sudo` | Pasta removida |
| 5.4.7 | R | `rm -rf ~/.docker` e `sudo groupdel docker` (se o grupo ainda existir) | Sem erro, ou "não existe" |
| 5.4.8 | C | `command -v docker containerd; ls -d /var/lib/docker /var/lib/containerd ~/almoxarifado-mvp 2>&1; getent group docker; ip -brief link \| grep -E 'docker\|br-\|veth'` | Nenhum binário, as 3 pastas com `No such file or directory`, sem grupo `docker`, sem interfaces do Docker (se ainda aparecerem, somem no reinício de 11.7) |
| 5.4.9 | C | `df -h /` | Espaço livre registrado |

## 6. Interface gráfica desligada na inicialização

Os pacotes da interface **continuam instalados** (opção C); só não sobem no boot.

| # | Quem | Ação | Esperado |
|---|---|---|---|
| 6.1 | C | `systemctl get-default` | `graphical.target` (antes da mudança) |
| 6.2 | R | `sudo systemctl set-default multi-user.target` | `Created symlink ... default.target → .../multi-user.target`. Vale a partir do próximo boot (11.7); a sessão gráfica atual continua até lá |
| 6.3 | C | `systemctl get-default` | `multi-user.target` |

**Desfazer:** `sudo systemctl set-default graphical.target` (vale no próximo boot).
**Usar a interface uma vez, sem mudar o padrão** (no teclado do notebook): `sudo systemctl start lightdm`; para voltar ao modo texto: `sudo systemctl stop lightdm`.

## 7. Energia, tampa e rede sem fio (ADR-002)

| # | Quem | Ação | Esperado / parada |
|---|---|---|---|
| 7.1 | R | `sudo mkdir -p /etc/systemd/logind.conf.d` e criar `/etc/systemd/logind.conf.d/10-avante.conf` com: `[Login]`, `HandleLidSwitch=ignore`, `HandleLidSwitchExternalPower=ignore`, `HandleLidSwitchDocked=ignore` | Arquivo criado; vale a partir do reinício em 11.7 |
| 7.2 | R | `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target` | 4 linhas `Created symlink ... → /dev/null` |
| 7.3 | C | `nmcli -t -f DEVICE,TYPE,STATE device` | A cabeada `connected`. Se a sem fio (`wifi`) estiver `connected`: **parar e consultar**; proposta: R executa `sudo nmcli radio wifi off` (persiste após reinício; desfazer com `sudo nmcli radio wifi on`) |

**Desfazer:** `sudo rm /etc/systemd/logind.conf.d/10-avante.conf` e `sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target`.

## 8. Hora em UTC (ADR-015)

| # | Quem | Ação | Esperado |
|---|---|---|---|
| 8.1 | R | `sudo timedatectl set-timezone Etc/UTC` | Sem erro |
| 8.2 | C | `systemctl is-active systemd-timesyncd` | `active`. Se o serviço não existir: R executa `sudo apt install systemd-timesyncd` |
| 8.3 | C | `timedatectl` | `Time zone: Etc/UTC`, `System clock synchronized: yes`, `NTP service: active` |

**Desfazer:** `sudo timedatectl set-timezone America/Sao_Paulo`.

## 9. Atualizações automáticas de segurança (Volume 06 §3.3)

**Atenção, específico do Mint:** a configuração padrão do `unattended-upgrades` procura a origem `Linuxmint:<codinome>-security`, que não existe. Sem o passo 9.4, o serviço roda mas **não aplica nenhuma correção**. As correções de segurança vêm da origem do Ubuntu `noble-security`.

| # | Quem | Ação | Esperado / parada |
|---|---|---|---|
| 9.1 | C | `systemctl is-enabled mintupdate-automation-upgrade.timer 2>&1` | `disabled` ou "não existe". Se `enabled`: **parar e consultar** (dois mecanismos de atualização automática ao mesmo tempo) |
| 9.2 | R | `sudo apt install unattended-upgrades` | Instalado |
| 9.3 | R | `sudo dpkg-reconfigure -plow unattended-upgrades` → responder "Sim" | Cria `/etc/apt/apt.conf.d/20auto-upgrades` |
| 9.4 | R | Criar `/etc/apt/apt.conf.d/52avante-unattended` com: `Unattended-Upgrade::Origins-Pattern { "origin=Ubuntu,archive=noble-security"; };`, `Unattended-Upgrade::Automatic-Reboot "true";` e `Unattended-Upgrade::Automatic-Reboot-Time "04:30";` | 04:30 UTC = 01:30 em Brasília, dentro da janela 1h–5h do Volume 04 |
| 9.5 | C | `cat /etc/apt/apt.conf.d/20auto-upgrades` | `APT::Periodic::Update-Package-Lists "1";` e `APT::Periodic::Unattended-Upgrade "1";` |
| 9.6 | R | `sudo unattended-upgrade --dry-run --debug 2>&1 \| grep -i "allowed origins"` | A lista inclui `origin=Ubuntu,archive=noble-security` |
| 9.7 | R | `sudo unattended-upgrade --dry-run --debug 2>&1 \| grep -iE "packages that will be upgraded\|no packages found"` | Uma das duas linhas (prova que a origem casa com os repositórios configurados). Erro de origem ou de repositório → parar |

**Desfazer:** `sudo rm /etc/apt/apt.conf.d/52avante-unattended` e `sudo apt purge unattended-upgrades`.

## 10. Firewall básico com reversão automática

Regra: tudo que entra é negado, menos SSH vindo da rede local (`<REDE_LOCAL>`), tráfego de retorno, loopback e ICMP. A R0-07 acrescenta a porta 443 e a VPN. As regras **só se tornam permanentes depois** de confirmado que o SSH continua funcionando. Alternativa aceita: fazer toda a seção no teclado do notebook. O Docker já foi removido (seção 5), então nada mais escreve regras de firewall.

| # | Quem | Ação | Esperado |
|---|---|---|---|
| 10.1 | R | `sudo apt install nftables` | Instalado (o serviço `nftables` **não** é habilitado ainda) |
| 10.2 | R | Criar `/etc/nftables-avante.conf` com o conteúdo do quadro abaixo, trocando `<REDE_LOCAL>` pela rede de 4.1.1 | Arquivo criado |
| 10.3 | R | `sudo nft -c -f /etc/nftables-avante.conf` | Sem saída (sintaxe válida). Erro → corrigir antes de seguir |
| 10.4 | R | Agendar a reversão **antes** de aplicar: `sudo systemd-run --on-active=5min --unit=nft-reverter /usr/sbin/nft flush ruleset` | `Running timer as unit: nft-reverter.timer` |
| 10.5 | R | Aplicar: `sudo nft -f /etc/nftables-avante.conf` | Sem saída |
| 10.6 | R | Em **nova** sessão, dentro de 5 min: `ssh avante-servidor` | Entra. **Se não entrar: não fazer nada**; em 5 min as regras são apagadas sozinhas |
| 10.7 | R | Confirmado o SSH, cancelar a reversão: `sudo systemctl stop nft-reverter.timer` | `systemctl list-timers` não mostra mais `nft-reverter` |
| 10.8 | R | Tornar permanente: `sudo cp /etc/nftables-avante.conf /etc/nftables.conf && sudo systemctl enable --now nftables` | Serviço `active (exited)` |
| 10.9 | R | Conferir: `sudo nft list ruleset` | Mostra a tabela `inet filter` com `policy drop` na entrada e a regra da porta 22 para `<REDE_LOCAL>` |
| 10.10 | R | De outro aparelho da rede local, testar uma porta fechada (ex.: `nc -vz <IP_SERVIDOR> 631` ou `nc -vz <IP_SERVIDOR> 80`) | Sem resposta / tempo esgotado |

```
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;
        iif "lo" accept
        ct state established,related accept
        ct state invalid drop
        meta l4proto { icmp, ipv6-icmp } accept
        ip saddr <REDE_LOCAL> tcp dport 22 accept
    }
    chain forward {
        type filter hook forward priority filter; policy drop;
    }
    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

**Conferir as regras a qualquer momento:** `sudo nft list ruleset`.
**Desfazer na mão** (no teclado do notebook): `sudo nft flush ruleset` (efeito imediato) e `sudo systemctl disable nftables` (não volta no próximo boot).

## 11. Verificações finais

| # | Quem | Verificação | Esperado |
|---|---|---|---|
| 11.1 | C | `grep -E '^(NAME\|VERSION)=' /etc/os-release` e `grep DISTRIB_RELEASE /etc/upstream-release/lsb-release` | Linux Mint 22.3; base `24.04` |
| 11.2 | C | `systemctl get-default` | `multi-user.target` |
| 11.3 | C | `systemctl is-active lightdm` (depois do reinício de 11.7) | `inactive` |
| 11.4 | C | `ss -tuln` | Registrar as portas em escuta (sem IPs). Serviços de desktop que ficam rodando (ex.: `cups` na 631, `avahi` na 5353) são barrados pelo firewall; desligá-los vira sugestão de backlog, fora desta tarefa |
| 11.5 | C | `free -m` (com o sistema em repouso, ≥ 5 min após o boot) | Valor de `used` registrado, para comparar com os ~350 MB do Volume 04 §4.1 (estimativa para Debian sem interface; o Mint tende a usar mais) |
| 11.6 | C | `lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS` e `swapon --show` | Layout atual registrado (partições, sistema de arquivos, se há LVM ou criptografia, troca em partição ou arquivo). Nada é alterado |
| 11.7 | R | `sudo reboot`; medir o tempo até `ssh avante-servidor` voltar a funcionar | Volta sozinho, em modo texto; tempo registrado (RNF-06 pede < 5 min para o serviço, medido de novo na R1) |
| 11.8 | R | Fechar a tampa por 10 min; depois `ssh avante-servidor uptime` | Responde; `uptime` mostra que não reiniciou |
| 11.9 | R | Queda de energia (só agora, antes da produção, sem dados): com a bateria removida ou descarregada, tirar da tomada com o sistema ligado, esperar 30 s e religar a tomada | Registrar se liga sozinho (BIOS, 3.1) e o tempo até o SSH voltar. Se não ligar sozinho: registrar a dependência de nobreak |
| 11.10 | C | `journalctl -b -p err --no-pager \| tail -20` (se o usuário estiver no grupo `adm`; senão R com `sudo`) | Nenhum erro inesperado; os existentes registrados |
| 11.11 | C | `id -nG` | A lista de grupos do `<USUARIO>` inclui `sudo` e não inclui `docker` (registrar só "inclui sudo: sim/não") |
| 11.12 | R | `sudo passwd -S root` | Segunda coluna `L` (senha do root bloqueada, padrão do Mint) |

## 12. Registro

O Claude Code transcreve na ficha (§6) **só** valores medidos nesta execução, com data, sem número de série, MAC, IP, nome de usuário ou chave. Item não executado fica marcado como "não executado" com o motivo. A R0-02 só é marcada como concluída no Volume 12 com todos os critérios de aceite do plano atendidos ou com as exceções aprovadas pelo responsável.
