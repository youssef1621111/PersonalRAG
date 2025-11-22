</head>
<body>
  <header>
    <h1>PersonaRAG</h1>
    <p>A small, console-based Retrieval-Augmented Generation (RAG) study assistant built with TypeScript, Google Gemini, and PostgreSQL (pgvector).</p>
  </header>

  <section>
    <h2>Key features</h2>
    <ul>
      <li>Index documents (.pdf, .docx, .pptx, .txt) into a pgvector-backed database.</li>
      <li>Fast vector search using HNSW (vector_cosine_ops).</li>
      <li>Multiple personas (switchable) that alter tone but keep answers grounded in retrieved content.</li>
      <li>Retry/backoff for API calls and conversation history support.</li>
    </ul>
  </section>

  <section>
    <h2>Quick start</h2>
    <ol>
      <li>Install Node.js (LTS) and create a Neon/Postgres DB with <code>pgvector</code> enabled.</li>
      <li>Create a <code>.env</code> file in the project root (example below).</li>
      <li>Put lesson files into <code>./lessons</code> and run the indexer.</li>
      <li>Start the assistant and ask questions or switch personas.</li>
    </ol>

    <h3>Example <code>.env</code></h3>
    <pre><code>GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
DB_HOST="your-host"
DB_PORT=5432
DB_USER="your-user"
DB_PASSWORD="your-password"
DB_NAME="neondb"
LESSON_FOLDER="lessons"
EMBED_MODEL="text-embedding-004"
CHUNK_SIZE=1000
CHUNK_OVERLAP=200
DELAY_BETWEEN_EMBEDS=0.2
</code></pre>

    <h3>Index documents</h3>
    <pre><code>npx ts-node index_builder.ts</code></pre>

    <h3>Run the assistant</h3>
    <pre><code>npx ts-node teacher.ts
# switch personas during runtime, e.g.:
# switch doctor
# switch coach
</code></pre>
  </section>

  <section>
    <h2>Database schema (short)</h2>
    <pre><code>CREATE EXTENSION IF NOT EXISTS vector;
-- create lesson_vectors and processed_files tables
-- create hnsw index on lesson_vectors.vector USING vector_cosine_ops
</code></pre>
  </section>

  <section>
    <h2>Files</h2>
    <ul>
      <li><code>index_builder.ts</code> — ingestion and embedding pipeline</li>
      <li><code>teacher.ts</code> — retrieval, persona prompt injection, and CLI</li>
      <li><code>database_schema.sql</code> — SQL to create tables and indexes</li>
      <li><code>.env.example</code> — environment variables</li>
    </ul>
  </section>

  <section>
    <h2>Notes</h2>
    <ul>
      <li>Embeddings: <code>text-embedding-004</code> (768-dim).</li>
      <li>Generation model: <code>gemini-1.5-flash</code> for persona outputs.</li>
      <li>Adjust <code>CHUNK_SIZE</code> and <code>CHUNK_OVERLAP</code> to match your documents.</li>
    </ul>
  </section>

  <footer>
    <p class="badge">Simple HTML README — ready for GitHub</p>
  </footer>
</body>
</html>
