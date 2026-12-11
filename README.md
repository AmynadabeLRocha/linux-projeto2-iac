# Linux Projeto 2 — Infraestrutura como Código (IaC)

![Bash](https://img.shields.io/badge/Bash-Shell_Script-4EAA25?logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Debian-FCC624?logo=linux&logoColor=black)
![Apache](https://img.shields.io/badge/Apache-HTTP_Server-D22128?logo=apache&logoColor=white)

Script Bash que automatiza a atualização do servidor, a instalação do Apache e o deploy de uma aplicação web estática em ambientes Linux. Projeto desenvolvido para o curso de Linux da DIO.

## Estrutura provisionada

| Componente       | Pacote / Caminho                        | Função                                            |
|------------------|-----------------------------------------|---------------------------------------------------|
| Servidor Web     | `apache2`                               | Hospedagem e entrega das páginas HTTP             |
| Descompactador   | `unzip`                                 | Extração do pacote `.zip` da aplicação            |
| Diretório Temp   | `/tmp`                                  | Download e extração dos arquivos antes do deploy  |
| Diretório Web    | `/var/www/html`                         | Pasta raiz onde o site fica publicado             |

O script realiza o download direto do repositório modelo e publica todo o front-end (HTML, CSS, JS e imagens) no diretório padrão do servidor.

## Como executar

```bash
git clone https://github.com/AmynadabeLRocha/linux-projeto2-iac.git
cd linux-projeto2-iac
chmod +x script-iac2.sh
sudo ./script-iac2.sh
```

> Requer Linux (Ubuntu/Debian), conexão com a internet e privilégios de root. Recomendado testar em uma máquina virtual.

## O que o script faz

1. Atualiza a lista de pacotes e o sistema operacional (`apt-get update` e `apt-get upgrade -y`)
2. Instala o servidor web `apache2` e o utilitário `unzip`
3. Baixa o arquivo `main.zip` da aplicação no diretório `/tmp`
4. Descompacta o projeto e copia todos os arquivos para `/var/www/html`

## Verificação

```bash
systemctl status apache2         # verifica se o serviço está ativo
ls -la /var/www/html             # lista os arquivos copiados para o servidor
curl -I http://localhost         # testa a resposta HTTP (esperado: 200 OK)
```

Você também pode acessar `http://<IP-DO-SERVIDOR>` pelo navegador para visualizar o site no ar.

## Créditos e Observação

Projeto educacional desenvolvido durante o bootcamp da **Digital Innovation One (DIO)**, utilizando a aplicação base disponibilizada pelo instrutor **Denilson Bonatti** ([denilsonbonatti/linux-site-dio](https://github.com/denilsonbonatti/linux-site-dio)).

## Autor

**Amynadabe L. Rocha** — [@AmynadabeLRocha](https://github.com/AmynadabeLRocha)
