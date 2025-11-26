<h1>2.1 Endpoints</h1>

<p>
A <strong>SuperHero API</strong> possui uma estrutura mais simples: 
todos os dados podem ser obtidos através de três tipos principais de endpoints.
</p>

<table>
  <thead>
    <tr>
      <th>Tipo</th>
      <th>Endpoint</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Personagem por ID</strong></td>
      <td><code>/api/TOKEN/{id}</code></td>
      <td>Retorna todas as informações de um herói específico.</td>
    </tr>
    <tr>
      <td><strong>Busca por Nome</strong></td>
      <td><code>/api/TOKEN/search/{name}</code></td>
      <td>Busca um ou mais personagens pelo nome.</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>🧭 Exemplos de Requisições (GET)</h3>

<p><strong>🔹 Personagem por ID</strong></p>
<pre><code>GET https://superheroapi.com/api/TOKEN/70</code></pre>

<p><strong>🔹 Pesquisar personagem por nome</strong></p>
<pre><code>GET https://superheroapi.com/api/TOKEN/search/spider</code></pre>

<hr />

<h3>Parâmetros Retornados</h3>

<p>A resposta da API inclui várias categorias, como:</p>

<ul>
  <li><strong>id</strong> → Identificador do personagem</li>
  <li><strong>name</strong> → Nome oficial</li>
  <li><strong>powerstats</strong> → Inteligência, força, poder, etc.</li>
  <li><strong>biography</strong> → Nome real, editor, primeira aparição...</li>
  <li><strong>appearance</strong> → Altura, peso, raça, gênero...</li>
  <li><strong>work</strong> → Ocupação e base</li>
  <li><strong>connections</strong> → Grupos afiliados, familiares</li>
  <li><strong>image</strong> → URL da imagem oficial</li>
</ul>

<hr />

<h3>🔍 Dados Mais Importantes</h3>

<p>Para este projeto, utilizamos principalmente:</p>

<ul>
  <li><strong>id</strong></li>
  <li><strong>name</strong></li>
  <li><strong>image.url</strong></li>
  <li><strong>biography.full-name</strong></li>
  <li><strong>biography.publisher</strong></li>
  <li><strong>powerstats</strong></li>
</ul>