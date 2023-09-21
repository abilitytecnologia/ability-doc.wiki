Criar novo projeto e configurar database.yml

seguir esse tutorial
https://www.mintbit.com/blog/multitenant-rails-application-using-acts-as-tenant-and-devise

Open application.rb in folder config and add the code bellow in class Application config.hosts = nil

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

Abra o arquivo views/layouts/application.html.erb e cole o código abaixo dentro da tag <body> e antes da tag <%= yield %>

```Ruby
<span class="navbar-text">
<% if user_signed_in? %>
<%= button_to "Desconectar", destroy_user_session_path, method: :delete, class: "btn btn-danger" %>
<% end %>
</span>
```

Abra o arquivo routes.rb e defina a página principal

```Ruby
root "index#index"
```

Crie um novo projeto e defina um subdomínio
http://127.0.0.1:3000/projects