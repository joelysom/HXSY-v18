# HXSY v18 - laboratorio IMPACT

Servidor legado adaptado para o cliente IMPACT v18, com instalacao nova e isolada.
Este pacote experimental nao equivale a um servidor v18 nativo completo.

## Instalacao

Debian/Ubuntu x86_64. Instale em uma VM de testes com ao menos 8 GB RAM e 8 GB livres.
Baixe `HXSY-v18.zip` e `instalador.sh` da mesma release e mantenha juntos:

```bash
sudo bash instalador.sh --ip=192.168.1.100
```

Padroes: `/root/hxsy_v18`, bancos `HXSY18_Account`, `HXSY18_Game`, `HXSY18_Member`
e papel `hxsy18_game`. O instalador recusa pastas, bancos e papel ja existentes.
Instala as dependencias, verifica SHA256, configura os IPs/portas em INIs, ELFs e SQL,
cria schemas e catalogos limpos, gera uma conta inicial e inicia os seis servicos.
Nao inclui contas, personagens, senhas ou logs da VM de origem. Nunca apaga bancos.

Portas padrao para o cliente: Login16543, World15567, Zone20020.
Use `--port-offset` para outras portas (o padrao e 10000 sobre as portas antigas).
Nao e necessario instalar sobre o HXSY v15; o diretorio e os bancos sao separados.
As credenciais geradas ficam em `installer/credenciais.txt`, somente root.

```bash
cd /root/hxsy_v18
./status
./start --daemon
./stop
./account_creator.sh
./account_creator.sh gm NomeDoPersonagem 8
```

Alguns ELFs exigem i386 e `vsyscall=emulate`. Se faltar a opcao do kernel,
o instalador preserva o GRUB e solicita reinicio manual antes de iniciar o jogo.
Nao faz reboot automatico. Nao abre portas do firewall nem altera a rede da VM.

## Cliente

Requer o Ready Client IMPACT v18 correspondente, disponibilizado separadamente.
No launcher configure IP e porta16543. Nao execute o atualizador oficial X-Legend.
O cliente e os seus modelos/texturas nao sao anexados neste repositorio.

## Revisao incluida

- Reconhecimento de armas19/20/21 nos eventos de equipamento da campanha;
  Stellar Sphere recebe a arma normal23022 apos o prologo; arma temporaria23009.
- Rotas de equipamento para os quatro corpos, incluindo Shota.
- Conversao da chave de objetivos da missao nas atualizacoes e na carga inicial;
  contadores/checks deixam de usar a disposicao de bits do cliente antigo.
- Preserva as adaptacoes anteriores de login/criacao, HUD, inventario, cenas e combate.

Validacao nativa e de arquivos nao comprova gameplay. A verificacao visual da entrega
de armas e dos contadores desta revisao fica pendente de teste do jogador.
Atalhos persistentes, skill temporaria da Sigrun, desconexoes e outros recursos
modernos continuam com pendencias registradas. Leia `TESTES.json` da release.
