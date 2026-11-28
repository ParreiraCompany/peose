# MENTAL CORE

Plataforma de cálculo mental em português, com frontend responsivo e backend real. Não exige bibliotecas externas nem chaves de API. Node.js 22.13+ e SQLite integrado.

## Iniciar no Windows

1. Instale Node.js 22 LTS ou mais recente.
2. Extraia o ZIP e abra a pasta `mental-core` no terminal (PowerShell).
3. Execute `npm start`.
4. Abra http://localhost:3000 no navegador. Mantenha o terminal aberto.

O banco SQLite é criado automaticamente. `npm test` executa os testes matemáticos e de integração. A configuração opcional pode ser copiada de `.env.example` para `.env`. Não é necessário `npm install`.

## Multiplayer

Abra dois navegadores (ou um normal e outro anônimo) e entre como dois visitantes (sessões de navegador distintas). Na arena online, crie uma sala privada, copie o link/código e entre pela segunda sessão. Marque ambos como prontos e inicie. Para disputar Elo, ambos devem buscar a mesma operação no matchmaking competitivo.

Para jogar em outro dispositivo da rede, use o IP local do servidor em vez de `localhost` e permita a porta 3000 no firewall se necessário. Para internet, publique em um servidor HTTPS com armazenamento persistente; links localhost não são públicos. Não exponha o computador pessoal diretamente à internet.

## Publicar

Exemplo genérico para hospedagem compatível com Node.js, processo de longa duração e disco persistente: envie a pasta para seu repositório, configure Node 22.13+, comando de início `npm start`, porta conforme variável PORT do provedor, volume persistente e `DB_PATH` apontando para o arquivo SQLite nesse volume. Configure HTTPS e `SECURE_COOKIE=1`. Use uma única instância do servidor. O proxy deve preservar o host original; o servidor verifica a origem dos POSTs. A URL pública gerada pela hospedagem pode ser compartilhada. A aplicação não foi publicada automaticamente. Faça backups do banco, configure monitoramento e revise a segurança antes de divulgar para grande público.

## Arquitetura

- `public/math.mjs`: geração determinística, limites, frações racionais, arredondamento e validação BigInt.
- `public/app.mjs`: interface, cronômetro local `performance.now()`, treino, histórico, revisão, apelido de visitante e integração da API.
- `public/style.css`: identidade neon clara/escura, responsividade e controles de teclado.
- `public/sw.js`: cache offline em localhost/HTTPS após carregamento. Sincronização de histórico individual ao reconectar.
- `server.mjs`: servidor HTTP, identidade anônima automática, cookies HttpOnly/SameSite, rate limiting, salas, matchmaking e Elo. A sincronização utiliza consultas HTTP a cada 800 ms (não WebSockets). O servidor gera a sequência, valida cada resposta e impede envios duplicados. Não entrega respostas antecipadas.
- `schema.sql`: tabelas para visitantes, sessões, histórico, partidas e rating. SQLite em disco; salas ativas e filas em memória.
- `tests/`: testes automatizados.

## Regras

Cada acerto vale 100 pontos mais bônus de velocidade entre 0 e 40 pontos (`floor(40 - ms/500)`, limitado). Erros e pulos valem zero. Nas corridas e partidas por tempo, vence quem mais acertar, depois maior pontuação, depois menor tempo de conclusão. Em precisão, vence maior taxa de acertos, depois acertos e tempo. Elo inicial 1000, K=32, apenas partidas ranqueadas 1×1 nas quais ambos enviaram respostas. Rankings separados por modalidade e geral. Não há bots, dados fictícios, chat nem estimativas de QI. Resultados solo não alteram Elo. Modo misto usa pesos probabilísticos, não quotas exatas por sessão.

## Limites desta versão

Implementação inicial funcional, não produto final auditado. React/Next, Supabase, PostgreSQL e WebSockets foram substituídos por JS nativo, Node e SQLite para permitir execução sem credenciais. Não há cadastro, login, e-mail nem senha. O visitante recebe um apelido automático, editável no menu. A sessão usa um cookie privado com validade de 30 dias; apagar cookies, expirar a sessão ou trocar de navegador pode fazer perder acesso ao ranking anterior. Bancos antigos mantêm tabelas legadas sem uso; os rankings anteriores de contas não são migrados. Avatar editável, opções avançadas de perfil, sincronização de preferências, comparação ao vivo com recordes, radar/mapa de calor, análises mais detalhadas, distribuição de tempos, períodos semanal/mensal selecionáveis e antitrapaça avançado ainda não estão implementados. O modo adaptativo é heurístico básico. Dificuldades intermediárias têm variação limitada; pesos e configurações são normalizados. Não há compensação precisa de latência: o servidor mede tempo de entrega da pergunta até recebimento da resposta, incluindo rede. Salas persistem na memória por até duas horas e permitem reconexão enquanto a instância estiver ativa; reiniciar o servidor encerra partidas em andamento. Não há auditoria de segurança, testes de carga ou verificação visual em todos os dispositivos. Use apelidos, não nomes completos. Não compartilhe cookies de sessão.

## Correção v1.1.1
A conexão de visitante não deve mais reconstruir a tela de configuração durante o preenchimento. A arena online verifica se o cookie foi aceito e informa quando o backend não está disponível (inclusive GitHub Pages). Atualize todos os arquivos e recarregue a página com Ctrl+F5. No Render, use Web Service e não Static Site. Em caso de erro, abra F12 > Console e envie a mensagem.
