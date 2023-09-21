Criar novo projeto e configurar database.yml

seguir esse tutorial
https://www.mintbit.com/blog/multitenant-rails-application-using-acts-as-tenant-and-devise

depois criar a página principal

rails g controller index

Vá na pasta views/index e crie o arquivo index.html.erb
Cole o código

```Html
<h1>Página principal<h1>
```

Vá no arquivo app/controllers/index_controller.rb e cole o código

```Ruby
def index
end
```