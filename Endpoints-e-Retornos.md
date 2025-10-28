<h1>2.1 Endpoints</h1>

<p>
A API da <strong>Marvel Developer</strong> oferece diversos endpoints públicos para acesso às informações sobre personagens, quadrinhos, séries e eventos.  
Abaixo estão os principais endpoints utilizados neste projeto:
</p>

<table>
  <thead>
    <tr>
      <th>Tipo de Recurso</th>
      <th>Endpoint</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Personagens</strong></td>
      <td><code>/v1/public/characters</code></td>
      <td>Retorna uma lista de personagens ou um personagem específico.</td>
    </tr>
    <tr>
      <td><strong>Quadrinhos (Comics)</strong></td>
      <td><code>/v1/public/comics</code></td>
      <td>Retorna uma lista de HQs ou uma HQ específica.</td>
    </tr>
    <tr>
      <td><strong>Séries (Series)</strong></td>
      <td><code>/v1/public/series</code></td>
      <td>Retorna uma lista de séries ou uma série específica.</td>
    </tr>
    <tr>
      <td><strong>Eventos (Events)</strong></td>
      <td><code>/v1/public/events</code></td>
      <td>Retorna uma lista de eventos ou um evento específico.</td>
    </tr>
    <tr>
      <td><strong>Histórias (Stories)</strong></td>
      <td><code>/v1/public/stories</code></td>
      <td>Retorna uma lista de histórias ou uma história específica.</td>
    </tr>
  </tbody>
</table>

<hr />

<h3>🧭 Exemplos de Requisições (GET)</h3>

<p><strong>🔹 Todos os personagens</strong></p>
<pre><code>GET https://gateway.marvel.com/v1/public/characters?ts=1&apikey={PUBLIC_KEY}&hash={HASH_MD5}</code></pre>

<p><strong>🔹 Personagem específico (por ID)</strong></p>
<pre><code>GET https://gateway.marvel.com/v1/public/characters/{characterId}?ts=1&apikey={PUBLIC_KEY}&hash={HASH_MD5}</code></pre>

<p><strong>🔹 HQs de um personagem</strong></p>
<pre><code>GET https://gateway.marvel.com/v1/public/characters/{characterId}/comics?ts=1&apikey={PUBLIC_KEY}&hash={HASH_MD5}</code></pre>

<p><strong>🔹 Séries de um personagem</strong></p>
<pre><code>GET https://gateway.marvel.com/v1/public/characters/{characterId}/series?ts=1&apikey={PUBLIC_KEY}&hash={HASH_MD5}</code></pre>

<p><strong>🔹 Eventos de um personagem</strong></p>
<pre><code>GET https://gateway.marvel.com/v1/public/characters/{characterId}/events?ts=1&apikey={PUBLIC_KEY}&hash={HASH_MD5}</code></pre>

<hr />

<h3>🔐 Parâmetros de Autenticação</h3>

<p>Todos os endpoints exigem <strong>três parâmetros obrigatórios</strong> na URL:</p>

<table>
  <thead>
    <tr>
      <th>Parâmetro</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>ts</code></td>
      <td>Timestamp (número aleatório ou tempo atual, usado no hash).</td>
    </tr>
    <tr>
      <td><code>apikey</code></td>
      <td>Chave pública da sua conta Marvel Developer.</td>
    </tr>
    <tr>
      <td><code>hash</code></td>
      <td>Hash MD5 gerado a partir da concatenação <code>ts + privateKey + publicKey</code>.</td>
    </tr>
  </tbody>
</table>

<p>Exemplo de geração do hash:</p>
<pre><code>hash = md5(ts + privateKey + publicKey)</code></pre>

<hr />

<h3>⚙️ Parâmetros Opcionais</h3>

<table>
  <thead>
    <tr>
      <th>Parâmetro</th>
      <th>Tipo</th>
      <th>Descrição</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>limit</code></td>
      <td>int</td>
      <td>Define o número máximo de resultados retornados. (Padrão: 20)</td>
    </tr>
    <tr>
      <td><code>offset</code></td>
      <td>int</td>
      <td>Define o ponto inicial da listagem (para paginação).</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>string</td>
      <td>Retorna o personagem com o nome exato informado.</td>
    </tr>
    <tr>
      <td><code>nameStartsWith</code></td>
      <td>string</td>
      <td>Retorna personagens cujo nome começa com o valor informado.</td>
    </tr>
    <tr>
      <td><code>orderBy</code></td>
      <td>string</td>
      <td>Ordena os resultados (ex: <code>name</code>, <code>modified</code>, <code>-name</code>).</td>
    </tr>
  </tbody>
</table>

<hr />

<blockquote>
  💡 <strong>Dica:</strong><br>
  O acesso à API pode ser testado diretamente pelo 
  <a href="https://developer.marvel.com/docs#!/public/getComicsCollection_get_6" target="_blank">
  Portal da Marvel Developer</a>, utilizando sua chave pública e privada.  
  A autenticação pode levar alguns minutos para ser ativada após o cadastro.
</blockquote>

# 2.2 Parâmetros e Retornos:

 O principal parâmetro utilizado será o id, pois ele será o responsável pela busca e navegação entre os personagens.
 
 Já os dados que podem ser acessados da API são:

✅ id (int) → identificador do herói.

✅ name (String) → Nome do herói (Spider-Man / Homem-Aranha).

✅ description (String) → Biografia curta (se disponível).

✅ thumbnail (String) → Imagem oficial (em formato url).

✅ comics (String) → Quantidade e lista parcial de HQs.

✅ series (String) → Quantidade e lista parcial de séries.

✅ stories (String) → Quantidade e lista parcial de histórias.

✅ events (String) → Participação em eventos (com alguns nomes).

✅ urls (String) → Links oficiais (detalhes, wiki, HQs).
 
❌ modified (String) → Data da última atualização (não será utilizado).
