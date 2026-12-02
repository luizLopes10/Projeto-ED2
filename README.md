# Sistema de Gerenciamento de Estacionamento



## Sobre o sistema

O Sistema de Gerenciamento de Estacionamento é uma aplicação desenvolvida em linguagem C para facilitar o controle e a organização da movimentação de veículos em um estacionamento.

Por meio de um menu interativo no terminal, o usuário pode registrar a entrada e a saída de carros, motos e caminhões, consultar veículos estacionados e acompanhar a disponibilidade de vagas. O sistema possui capacidade para até 50 veículos e calcula automaticamente o valor a pagar de acordo com a categoria do veículo e seu tempo de permanência.

As informações são armazenadas em arquivos de texto, permitindo recuperar os registros dos veículos estacionados ao reiniciar o programa e manter um histórico das saídas realizadas.

## Funcionalidades

- Registro de entrada e saída de veículos.
- Controle de vagas disponíveis e ocupadas.
- Validação de placas no padrão Mercosul e prevenção de duplicidades.
- Consulta de veículos por placa ou modelo.
- Listagem de veículos por categoria.
- Cálculo automático do tempo de permanência e do valor a pagar.
- Armazenamento dos registros e histórico de saídas.
- Interface interativa e colorida no terminal.

## Tecnologias utilizadas

- Linguagem C
- GCC
- Arquivos de texto para armazenamento de dados
- Git e GitHub

## Como executar

É necessário ter o GCC instalado para compilar o código-fonte. No terminal, execute os comandos abaixo:

```bash
git clone https://github.com/luizLopes10/Projeto-ED2.git
cd Projeto-ED2
gcc main.c estacionamento.c arquivo.c -o estacionamento.exe
```

No Windows (PowerShell), inicie o sistema com:

```powershell
.\estacionamento.exe
```

Execute o programa na pasta do projeto. Na versão atual, informe os horários de entrada e saída no mesmo dia e utilize modelos de veículos sem espaços para preservar a leitura dos registros salvos.
