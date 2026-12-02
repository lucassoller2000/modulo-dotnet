# Módulo .NET

Repositório de exercícios, estudos e projetos desenvolvidos durante o módulo de .NET.

## Conteúdo

| Diretório | Descrição |
| :--- | :--- |
| `Aula1` | Introdução ao C# e primeiros projetos de console |
| `Aula2` | Exercícios com classes e aplicação Pet Store |
| `Aula3` | Estrutura de solução, projetos e testes |
| `Aula4` | Aplicações práticas, incluindo loja e simulador do Spotify |
| `Aula5` | Banco de dados SQL e integração com aplicações |
| `Aula6` | Desenvolvimento de APIs e projetos com Entity Framework |
| `Notas` | Anotações técnicas sobre SQL Server |
| `TCC` | Projeto final: sistema de reservas completo |

## Projeto Final — Booking

O diretório `TCC` contém uma aplicação de reservas dividida em:

* **API ASP.NET Core:** localizada em `TCC/Booking`
* **Frontend React:** localizado em `TCC/booking-app`

A solução backend está organizada nas seguintes camadas:

* `Crescer.Booking.Api`
* `Crescer.Booking.Dominio`
* `Crescer.Booking.Infra`

## Tecnologias

* C# e .NET
* ASP.NET Core
* Entity Framework
* SQL Server
* React
* Bootstrap
* Axios
* Jest e React Testing Library
* Visual Studio e Visual Studio Code

## Pré-requisitos

* .NET SDK
* SQL Server
* Node.js e npm
* Visual Studio ou Visual Studio Code

## Como Executar

### Backend

```bash
cd TCC/Booking
dotnet restore Crescer.Booking.sln
dotnet run --project src/Crescer.Booking.Api
```

> Consulte o arquivo `Crescer.Booking.Api/appsettings.json`, caso exista em sua versão local, e configure a *connection string* do banco de dados.

### Frontend

```bash
cd TCC/booking-app
npm install
npm start
```

O frontend estará disponível em `http://localhost:3000` por padrão.

### Executando um exercício

Cada projeto pode ser aberto separadamente pelo respectivo arquivo `.sln` ou diretório:

```bash
cd Aula1/MeuPrimeiroProjeto
dotnet restore
dotnet run
```

*(Os caminhos e comandos podem variar conforme o projeto escolhido).*

## Estrutura Geral

```text
modulo-dotnet/
├── Aula1/
├── Aula2/
├── Aula3/
├── Aula4/
├── Aula5/
├── Aula6/
├── Notas/
└── TCC/
    ├── Booking/
    └── booking-app/
```

## Contribuição

Este repositório foi desenvolvido com finalidade educacional.

1. Faça um fork do projeto.
2. Crie uma branch para a alteração.
3. Envie suas modificações por meio de um pull request.

## Autor

Desenvolvido por **Lucas Soller**.