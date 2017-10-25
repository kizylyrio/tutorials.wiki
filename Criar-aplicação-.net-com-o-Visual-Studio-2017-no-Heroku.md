Passos para deploy no Heroku usando VisualStudio 2017

- Criar repositório do github
- Clonar a pasta usando o git
- Acessar a pasta clonada via cli
```
cd PASTA_CLONADA
```
- Criar o projeto core com .NET Framework 4.5 ou superior e ASP.Net Core 1.0
- Fechar o Visual Studio 2017
- Fazer login no Heroku via cli
```
heroku login
```
- Criar o app no heroku
```
heroku create your-app-name
```
- Adicionar o BuildPack ao projeto
```
heroku buildpacks:set https://github.com/jaguado/dotnet-buildpack-vs2017.git
```
- No site da Heroku, abra o projeto criado e informe o caminho do solution file nas variaveis do projeto no Heroku, seguindo o modelo abaixo (Key | Value)
```
PROJECT | path/project_name.sln
```
- Conectar a pasta local com a aplicação no heroku
```
heroku git:remote -a your-app-name
```
- Commitar para o heroku
```
git add .
git commit -am "meu commit"
git push heroku master
```
- se der erro "Stack heroku-16 not supported"
```
heroku stack:set cedar-14
git push heroku master
```