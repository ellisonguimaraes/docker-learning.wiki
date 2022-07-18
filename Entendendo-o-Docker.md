# Docker

O *Docker* é uma tecnologia de virtualização de ambientes parecida com uma máquina virtual. Uma plataforma que permite criar, enviar e executar qualquer aplicativo, em qualquer lugar.

Um contêiner permite que os usuários empacotem um aplicativo com todas as suas dependências em uma unidade padronizada (contêiner) para desenvolvimento de software que poderá ser executado em ambientes distintos.

> O ***Docker*** chama de contêiner um espaço reservado na memória que é executado independentemente e isoladamente de outros *contêiners* ou do próprio *host*.

> O ***Docker*** permite o empacotamento de uma aplicação ou ambiente inteiro dentro de um contêiner, e a partir desse momento o ambiente inteiro torna-se portável para qualquer outro *host* que contenha o ***Docker*** instalado.

<br/>

## Benefícios

O *Docker* traz diversos benefícios, como:

- **Reprodutibilidade**: um container *Docker* é garantido como idêntico em qualquer sistema que possa executa-lo;

- **Isolamento**: dependências ou configurações dentro de um contêiner não afetarão instalações ou configurações em seu computador ou em outros contêiners que possam estar em execução;

- **Gerencimaento de ambiente**: o *Docker* facilita a manutenção de versões diferentes. Você pode ter um contêiner separado para teste, produção e desenvolvimento;

- **Integração contínua**: o *Docker* funciona bem como parte de *pipelines* de integração contínua com ferramentas como *Travis*, *Jenkins* e *Wercker*;

- **Repositório de imagens**: imagens prontas e disponíveis para uso.

<br>

## Imagens

Para poder ser executado, um contêiner possui associado a ele um sistema de arquivos completo e isolado de contêm as dependências e bibliotecas necessárias.

Este sistema de arquivos somente-leitura são conhecidas como **Imagens**; e, a partir das imagens que os contêiners são criados.

![Docker image](assets/imagens.png)

### Registry

O ***Registry*** é um repositório de imagens prontas para criar contêiners. É possível acessar através da URL [https://hub.docker.com](https://hub.docker.com).

<br>

## Instalando o Docker no Ubuntu

O **Docker** pode ser instalado usando o seguinte tutorial: [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/).

Após a instalação, podemos executar alguns comandos para verificar o funcionamento. São eles:

```sh 
sudo docker --version
sudo docker --help
sudo docker --info
```

> Lembre-se de reiniciar a máquina assim que instalar.

### Iniciando o docker
Podemos iniciar o docker utilizando o comando `sudo service docker start`.

