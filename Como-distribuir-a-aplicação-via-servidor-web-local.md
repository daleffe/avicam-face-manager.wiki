A aplicação pode ser executada localmente, através do navegador de sua preferência, ou distribuída via rede, através de um servidor web local ou hospedagem externa.

Vamos apresentar aqui como configurar o servidor web local para fornecer aos usuários de sua rede, sendo similar o procedimento em hospedagens compartilhadas.

### HTTPS
Devido ao fato de os leitores faciais não suportarem o protocolo HTTPS, **NÃO** deve ser habilitada a aplicação em um servidor com SSL.

## Instalação
Pode-se baixar o servidor web de sua preferência, aqui vamos mostrar a configuração usando o [MiniWeb](https://sourceforge.net/projects/miniweb/) ou o [Rebex Tiny Web Server](https://www.rebex.net/).

Primeiramente, baixe o [arquivo ZIP do repositório](https://github.com/daleffe/avicam-face-manager/archive/refs/heads/main.zip) e descompacte em sua pasta de preferência:

![image](https://github.com/daleffe/avicam-face-manager/assets/6420032/8038113c-4737-4bef-ba37-a530760e8db8)

#### MiniWeb
Copie o conteúdo da pasta recém baixada, conforme a imagem abaixo, e copie para a pasta **htdocs** do _MiniWeb_:

![image](https://github.com/daleffe/avicam-face-manager/assets/6420032/c0d23f16-9737-4d3b-b3c0-34378471d90d)

Posteriormente, inicie o servidor.

#### Rebex Tiny Web Server
Copie, igualmente, o conteúdo da pasta recém baixada, conforme a imagem abaixo, e copie para a pasta **wwwroot** do _Rebex TWS_:

![image](https://github.com/daleffe/avicam-face-manager/assets/6420032/9de0ddad-38e8-4dd0-9181-1b5daa20c338)

Ao final, inicie o serviço.

## Testes
Por padrão o **MiniWeb** trabalha na porta _8000_:

![image](https://github.com/daleffe/avicam-face-manager/assets/6420032/76b602b8-030d-41f3-87b0-0d9b1ea9810c)

O **Rebex** escuta na porta _1180_:

![image](https://github.com/daleffe/avicam-face-manager/assets/6420032/fd8445fb-9653-4d6f-b1a3-ca1a3d2e8baa)
