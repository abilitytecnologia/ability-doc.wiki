Criar um projeto usando bootstrap com banco postgres. O parâmetro -j esbuild, é para construir o JS e CSS para bootstrap.
```Ruby
rails new <project-name> -j esbuild --css bootstrap -d postgresql
```
Abre o editor de código e vá no arquivo database.yaml e configure o banco para acessar o postgres local
```Ruby
host: localhost
port: 5432
username: 
password: 
```
Teste sua aplicação
```
rails s
```
Veja qual porta a aplicação está sendo executada e abre ela no browser
```
http://127.0.0.1:3000
```