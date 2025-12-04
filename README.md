📘 Sistema de Cadastro de Usuários – Windows Forms (.NET)

Este projeto é um sistema simples desenvolvido em C# com Windows Forms para realizar o cadastro de usuários em um banco de dados.
O foco é apenas inserir dados no banco (Create), sem funções de edição, exclusão ou listagem avançada.

🗂 Estrutura do Projeto

CbandoDeDados.sln

CrudDotNet/

 ├── App.config
 
 ├── CbancoDeDados.csproj
 
 ├── Form1.cs              # Lógica do formulário
 
 ├── Form1.Designer.cs     # Componentes visuais
 
 ├── Form1.resx
 
 ├── Program.cs
 
 └── Properties/
 
       ├── AssemblyInfo.cs
       
       ├── Resources.Designer.cs
       
       ├── Resources.resx
       
       ├── Settings.Designer.cs
       
       └── Settings.settings
       
💻 Funcionalidade Principal
✅ Cadastro de Usuário

O sistema permite:

Informar dados do usuário no formulário

Enviar os dados para o banco de dados

Mostrar mensagens de confirmação ou erro

Não possui funcionalidades de:

Atualizar

Excluir

Listar registros

🧰 Tecnologias Utilizadas

C#

Windows Forms

.NET Framework

Acesso a banco via System.Data / SqlClient

Banco de dados configurado no App.config

⚙️ Requisitos

Visual Studio 2019 (ou superior)

.NET Framework compatível com o projeto

Banco de dados SQL configurado

ConnectionString válida no arquivo App.config

🖥 Interface

A interface utiliza Windows Forms, com campos de entrada e um botão para enviar o cadastro ao banco.

📄 Observações

Este projeto é ideal para:

Estudos básicos de C#

Aprender a conectar Windows Forms com banco de dados

Primeiros exemplos de inserção de dados

Projeto lecionado por:
João Kesley Carvalho Viana

Licença de uso educacional.

Permitido utilizar, modificar e estudar o código livremente,
desde que os créditos ao instrutor sejam mantidos.
