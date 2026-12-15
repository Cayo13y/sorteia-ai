# sorteia-ai
Sorteia um jogo que todos os amigos têm 🎲

## 🗺️ Roadmap

### Fase 1: Preparação
- [x] Criar repositório no GitHub
- [x] Organizar a estrutura de pastas
- [x] Primeiro commit
- [ ] Enviar pro GitHub
- [ ] Instalar PHP + MySQL

### Fase 2: Banco de dados
- [ ] Listar o que o projeto precisa salvar
- [ ] Modelar tabelas (salas, participantes, jogos, ligação participante↔jogo)
- [ ] Escrever o script `.sql` de criação
- [ ] Conectar com PDO via `.env`

### Fase 3: API em PHP
- [ ] Roteador simples
- [ ] `POST /salas`: criar sala e gerar código
- [ ] `POST /salas/{codigo}/entrar`: entrar com apelido
- [ ] `POST /jogos`: adicionar jogos
- [ ] `GET /salas/{codigo}`: ver participantes e jogos
- [ ] `POST /salas/{codigo}/sortear`: sortear um jogo em comum
- [ ] Respostas em JSON e tratamento de erros

### Fase 4: Front-end
- [ ] Tela inicial (criar/entrar em sala)
- [ ] Tela da sala (lista de amigos e jogos)
- [ ] Animação de roleta no sorteio
- [ ] Visual com Tailwind, responsivo pro celular

### Fase 5: Servidor
- [ ] VPS com Linux
- [ ] Configurar Nginx + PHP-FPM + MySQL
- [ ] Domínio + HTTPS (Let's Encrypt)

### Fase 6: Extras
- [ ] Capas dos jogos via API da RAWG
- [ ] Filtro por número de jogadores
- [ ] Veto de jogo
- [ ] Histórico de sorteios
- [ ] Atualização automática da sala
- [ ] Login de usuários

### Fase 7: Vitrine
- [ ] README com prints e diagrama
- [ ] Post no LinkedIn
