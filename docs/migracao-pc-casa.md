# Mudar o Nimbus da VPS para um PC em casa

> **No PC de casa:** clonar o repositório e dar `git checkout baileys-7` antes de seguir os passos.

**Resumo simples:** você vai instalar o Ubuntu num PC de casa, copiar duas "chaves" (os arquivos `.env`), trazer os dados do último backup, ligar um túnel da Cloudflare para o site continuar abrindo em sistema.nimbuspromocoes.com, e só então desligar a VPS.

## Contexto
Hoje tudo roda numa VPS pequena (1 CPU, 2 GB de RAM, disco 90% cheio, usando swap). Na VPS rodam o backend e o worker do WhatsApp pelo pm2, Postgres e Redis em Docker, o nginx servindo o site, o backup de hora em hora no cron e o pm2-logrotate. O objetivo é levar tudo para um PC de casa, manter o site público e deixar a VPS desligada como reserva por alguns dias antes de cancelar.

## 1. O que você precisa ter (compras e preparação)
- **PC:** pelo menos 4 GB de RAM (8 GB é o ideal), SSD com 60 GB ou mais e qualquer processador dos últimos 8 anos. Já fica bem mais folgado que a VPS.
- **Internet por cabo** (não Wi-Fi) e, se der, um **nobreak**. Se a luz ou a internet caírem, o site e o WhatsApp caem junto.
- Na BIOS do PC, ativar a opção que **liga o PC sozinho quando a energia volta** ("Restore on AC power loss = On"). No Ubuntu, desativar a suspensão.
- No roteador, **reservar um IP fixo** para o PC (DHCP reservation). O aviso de captcha manda o link `http://192.168.0.247:6080/vnc.html`, que está fixo em `backend/notifications/admin-notifier.js:132`. Ou o PC fica com esse IP, ou eu mudo o link.
- **Conta grátis na Cloudflare** com o domínio nimbuspromocoes.com apontando para ela (é só trocar os "nameservers" no site onde o domínio foi registrado). Com isso não precisa abrir porta no roteador, funciona mesmo que a operadora não te dê IP público (CGNAT) e o HTTPS já vem pronto.
- **Pendrive** de 8 GB para instalar o Ubuntu 24.04.

## 2. Instalar o sistema no PC (segue o `fresh_install.md`, Caminho A)
1. Instalar o Ubuntu 24.04 e depois o `git` e o `openssh-server`.
2. Dar ao PC acesso ao repositório privado no GitHub (chave SSH) e clonar na mesma pasta de hoje (`/root/NewNimbus`), para os scripts e o cron funcionarem sem ajustes.
3. **Copiar da VPS por `scp`** (nunca por e-mail ou chat) os arquivos `backend/.env` e `.env` (o da raiz). Eles precisam ser **os mesmos**, porque o `SESSION_ENC_KEY` abre a sessão do WhatsApp e o `BACKUP_ENC_KEY` abre os backups. Com chave nova, o backup não abre.
4. Rodar `bash deploy/install.sh`. Ele instala Node 22, Docker, PM2, nginx e as bibliotecas do Chromium, sobe Postgres e Redis, cria as tabelas, gera o site e liga backend e worker com início automático no boot.
5. Rodar `bash deploy/setup-backups.sh` para o backup de hora em hora. Atenção: o cron precisa do node do nvm (no crontab, use o caminho completo do node do nvm, por exemplo `~/.nvm/versions/node/v22.*/bin`, ou o backup falha em silêncio).
6. Instalar o `pm2-logrotate` com os mesmos limites de hoje (50M, 14 arquivos, compactado) para o disco não encher.
7. Instalar o `cloudflared` e criar um túnel `sistema.nimbuspromocoes.com → http://localhost:80`, rodando como serviço.

## 3. Dia da troca (fazer nesta ordem, à noite ou de madrugada)
O WhatsApp **não pode ficar ligado em dois lugares ao mesmo tempo**: a sessão cai (device_removed) e você teria que escanear o QR de novo.
1. Na VPS: `pm2 stop nimbus-worker nimbus-backend`. Isso só será feito com o seu OK na hora.
2. Na VPS: rodar um backup manual (`bash backend/scripts/backup-all.sh`) para levar os dados mais recentes, inclusive a sessão do WhatsApp.
3. No PC: restaurar esse backup pelo comando do `fresh_install.md`, seção "Restaurar dados", e depois `pm2 restart all`.
4. Na Cloudflare: apontar `sistema.nimbuspromocoes.com` para o túnel. Isso substitui o DNS que hoje aponta para o IP da VPS.
5. Na VPS: tirar o backup do cron (`crontab -e`), para as duas máquinas não gravarem backup no B2 ao mesmo tempo.

**Nada muda em:** Stripe (o webhook usa o mesmo domínio), login do Google (mesmo domínio), `PUBLIC_BASE_URL` e a extensão do Chrome (fala com o mesmo endereço).

## 4. Código: provavelmente só uma mudança
- Se o PC não ficar com o IP 192.168.0.247, eu mudo `backend/notifications/admin-notifier.js:132` para ler o link do VNC de uma variável `VNC_URL` no `.env`. Nesse caso também é preciso instalar o VNC (noVNC na porta 6080) no PC.

## 5. Como conferir que deu certo
- `curl localhost:3001/healthz` no PC responde OK.
- O site abre de fora de casa (pelo 4G do celular) em https://sistema.nimbuspromocoes.com e o login funciona.
- Em Admin → WhatsApp as sessões aparecem conectadas, sem pedir QR, e uma mensagem de teste chega no grupo.
- A primeira campanha ou repasse depois da troca é enviada normalmente.
- Uma hora depois, um backup novo aparece no B2 (Admin → Backups) e o alerta chega no WhatsApp.
- Reiniciar o PC: tudo volta sozinho (pm2, Docker e túnel).
- Deixar a VPS parada por cerca de 7 dias como reserva. Se der problema, é só `pm2 start` lá e voltar o DNS. Depois disso, cancelar a VPS.
