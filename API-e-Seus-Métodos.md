<h1>1️⃣ API e Seus Métodos</h1>

<h2>1.1 Método de Acesso</h2>
<p>
  A API pode ser acessada pelo link:
  <a href="https://superheroapi.com/" target="_blank">
    SuperHero API
  </a>
</p>

<h2>1.2 Método de Autenticação</h2>
<p>
  A SuperHero API utiliza um sistema simples de <strong>Token de Acesso</strong>, gerado ao criar uma conta no site.
</p>
<p>
  Após obter o token, o acesso é feito diretamente pela URL no padrão:
</p>

<pre><code>https://superheroapi.com/api/{TOKEN}/{ID}</code></pre>

<p>Não é necessário gerar hash, timestamp ou chaves múltiplas.</p>

<h2>1.3 Método de Chamada</h2>
<p>
  O método utilizado é o <strong>GET</strong>, que retorna informações de um personagem com base no <em>ID</em>.
</p>

<pre><code>GET https://superheroapi.com/api/{TOKEN}/{ID}</code></pre>

<p>
  Exemplo: Heroi ID 70 (Batman)
</p>

<pre><code>https://superheroapi.com/api/{TOKEN}/70</code></pre>