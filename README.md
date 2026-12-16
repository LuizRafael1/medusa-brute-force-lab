# medusa-brute-force-lab

## Brute Forcec em FTP

### Descobrindo o alvo

Antes de atacar, eu precisava confirmar que o FTP estava mesmo ativo na máquina vulnerável (Metasploitable2). Para isso foi feita uma varredura com o Nmap:

```bash
nmap -p 21 192.168.56.101
```

Porém o comando ficou travado! Pesquisando, entendi o motivo: como a rede é host-only, não existe um servidor DNS disponível, e o Nmap fica tentando (sem sucesso) descobrir o "nome" do host antes de escanear. A solução foi usar a flag `-n`, que pula essa etapa:

```bash
nmap -n -p 21 192.168.56.101
```

![Comparação do comando nmap com e sem a flag -n](images/01-nmap-porta-ftp.png)

Com isso, o scan confirmou a porta **21 aberta**, rodando o serviço **vsFTPd 2.3.4** — uma versão antiga e propositalmente vulnerável, usada no Metasploitable2.

### Montando as wordlists

Foi criada a wordlists, com nomes de usuário e senhas bem comuns (do tipo que as pessoas realmente usam e não deveriam). Incluí também a credencial real que eu já sabia que existia no Metasploitable2 (`msfadmin:msfadmin`), só pra confirmar que o ataque estava funcionando certinho:

![Conteúdo das wordlists de usuários e senhas](images/02-wordlists.png)

**Usuários (`users.txt`):** `user`, `msfadmin`, `admin`, `root`, `default`
**Senhas (`pass.txt`):** `123456`, `password`, `qwerty`, `msfadmin`, `default`

### Rodando o ataque

Pra testar as combinações, usei o Medusa com o módulo `ftp`, que já sabe lidar com esse protocolo sem precisar de nenhuma configuração extra:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

![Comando do Medusa antes da execução](images/03-comando.png)

### O que aconteceu

![Resultado do ataque com credencial encontrada](images/04-resultado.png)

O Medusa testou as combinações e encontrou uma credencial válida:

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

### Confirmando que funciona de verdade

Para ter certeza que a credencial encontrada realmente dava acesso, fiz o login manualmente:

```bash
ftp 192.168.56.101
```

![Validação do login via FTP](images/05-validacao-ftp-login.png)

O login foi aceito (`230 Login successful`), e usando o comando `ls` consegui ver os arquivos do servidor — prova de que o acesso era real, e não só uma senha "aceita" por acaso.

### O que daria pra fazer pra proteger esse serviço

- Trocar usuários e senhas padrão por credenciais fortes
- Bloquear um IP depois de várias tentativas erradas (ferramentas como fail2ban fazem isso)
- Usar SFTP em vez de FTP puro — o FTP tradicional manda a senha sem nenhuma criptografia
- Atualizar o serviço — essa versão do vsFTPd é antiga e tem outras vulnerabilidades conhecidas além do brute force