# Documentação de Erros e Soluções

Esta documentação lista uma série de erros encontrados durante o desenvolvimento do projeto, juntamente com as soluções adotadas para corrigi-los.


 **Erro: ActionView::Template::Error em `index.html.erb`**

**Antes do Erro:**
```erb
<% @weapons.each do |weapon| %>
  <p><%= weapon.title %></p>
<% end %>
```

**Mensagem de Erro:**
```
ActionView::Template::Error: undefined method `title' for #<Weapon:0x00007f8b7f8b14e8>
```

**Após a Correção:**
Corrigi o código para exibir corretamente o nome da arma.
```erb
<% @weapons.each do |weapon| %>
  <p><%= weapon.name %></p>
<% end %>
```

 **NoMethodError para `include_json`**
   - **Antes do Erro:**
     ```ruby
     expect(response.body).to include_json('enemy', enemy_attributes)
     ```
   - **Mensagem de Erro:**
     ```
     expected "{\"id\":1,\"name\":\"enim\",\"power_base\":4461,\"power_step\":672,\"level\":22,\"kind\":\"dragon\",\"created_at\":\"2024-02-09T00:59:22.292Z\",\"updated_at\":\"2024-02-09T00:59:22.292Z\"}" to respond to `include_json?`
     ```
   - **Solução:**
     Substituição do método `include_json` pelo matcher `have_json` da gem `rspec-json_matchers`.
     ```ruby
     expect(response.body).to have_json('enemy') do |enemy|
       expect(enemy['name']).to eq(enemy_attributes[:name])
       # ... outras verificações de atributos ...
     end
     ```

 **ActionController::ParameterMissing em `create`**
   - **Antes do Erro:**
     ```ruby
     post enemies_path, params: valid_attributes.to_json, headers: { 'CONTENT_TYPE' => 'application/json', 'ACCEPT' => 'application/json' }
     ```
   - **Mensagem de Erro:**
     ```
     param is missing or the value is empty: enemy
     ```
   - **Solução:**
     Ajuste da requisição `POST` para incluir corretamente os parâmetros em uma chave `:enemy`.
     ```ruby
     post enemies_path, params: { enemy: valid_attributes }.to_json, headers: { 'CONTENT_TYPE' => 'application/json', 'ACCEPT' => 'application/json' }
     ```

 **NoMethodError para `update`**
   - **Antes do Erro:**
     ```ruby
     if @enemy.update(enemy_params)
       # ...
     else
       # ...
     end
     ```
   - **Mensagem de Erro:**
     ```
     undefined method `update' for nil
     ```
   - **Solução:**
     Garantia de que o callback `set_enemy` estava incluído na ação `update` do `EnemiesController`.
     ```ruby
     before_action :set_enemy, only: [:show, :update, :destroy]
     ```

 **ActionController::RoutingError para Requisições DELETE**
   - **Antes do Erro:**
     ```ruby
     delete "/enemies/#{enemy.id}"
     ```
   - **Mensagem de Erro:**
     ```
     No route matches [DELETE] "/enemies/1"
     ```
   - **Solução:**
     Atualização do arquivo `routes.rb` para incluir a rota `DELETE` para a ação `destroy`.
     ```ruby
     resources :enemies, only: [:index, :create, :show, :update, :destroy]
     ```

 **Erro de sintaxe no método `set_enemy`**
   - **Antes do Erro:**
     ```ruby
     def set_enemy
       @enemy = Enemy.find(params[:id])
     rescue ActiveRecord::RecordNotFound => e
       render json: { message: e.message }, status: :not_found
     end
     ```
   - **Mensagem de Erro:**
     Erro de sintaxe devido ao posicionamento incorreto da cláusula `rescue`.
   - **Solução:**
     Correção da sintaxe movendo a cláusula `rescue` para fora da definição do método.
     ```ruby
     def set_enemy
       @enemy = Enemy.find(params[:id])
     rescue ActiveRecord::RecordNotFound => e
       render json: { message: e.message }, status: :not_found
     end
     ```

 **ActionController::RoutingError para GET /enemies**
   - **Antes do Erro:**
     ```ruby
     get enemies_path
     ```
   - **Mensagem de Erro:**
     ```
     No route matches [GET] "/enemies"
     ```
   - **Solução:**
     Inclusão da rota `index` para a ação `index` do `EnemiesController` no arquivo `routes.rb`.
     ```ruby
     resources :enemies, only: [:index, :create, :show, :update, :destroy]
     ```
  **Erro: ActionController::ParameterMissing em `PUT /enemies` quando o inimigo existe**

   - **Antes do Erro:**
     ```ruby
     def update
       if @enemy.update(enemy_params)
         # ...
       else
         # ...
       end
     end

     private

     def enemy_params
       params.require(:enemy).permit(:name, :power_base, :power_step, :level, :kind)
     end
     ```
   - **Mensagem de Erro:**
     ```
     ActionController::ParameterMissing: param is missing or the value is empty: enemy
     ```
   - **Solução:**
     Corrigido o código para incluir o parâmetro :enemy no corpo da requisição PUT.
     ```ruby
     put "/enemies/#{enemy.id}", params: { enemy: enemy_attributes }.to_json, headers: { 'CONTENT_TYPE' => 'application/json', 'ACCEPT' => 'application/json' }

     ```
  **Erro: ActionController::ParameterMissing em `update`**

   - **Antes do Erro:**
     ```ruby
     before(:each) { put "/enemies/#{enemy.id}", params: enemy_attributes}
     ```

   - **Mensagem de Erro:**
     ```
     ActionController::ParameterMissing: param is missing or the value is empty: enemy
     ```

   - **Após a Correção:**
     Atualizei a requisição PUT para incluir corretamente o parâmetro `:enemy` no corpo da requisição.
      Essa correção garante que o método `enemy_params` no controlador `EnemiesController` consiga extrair os atributos corretamente, evitando o erro de 
      parâmetro ausente.
     ```ruby
     before(:each) do
       put "/enemies/#{enemy.id}", params: { enemy: enemy_attributes }.to_json, 
                                headers: { 'CONTENT_TYPE' => 'application/json', 'ACCEPT' => 'application/json' }
     end
     ```



