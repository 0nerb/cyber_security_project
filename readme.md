# Ferramentas de cibersegurança para testes de força bruta

## Kali Linux
O Kali Linux é uma distribuição Linux baseada no Debian e mantida pela Offensive Security. Ela foi feita para testes de invasão (pentest), auditoria de segurança e perícia digital (forense). Vem com centenas de ferramentas já instaladas, organizadas por categoria: reconhecimento, análise de vulnerabilidades, ataques a senhas, redes sem fio, exploração e outras. Todas as ferramentas abaixo já vêm no Kali ou podem ser instaladas facilmente. Elas só devem ser usadas em ambientes autorizados: com contrato de pentest, em laboratórios próprios ou em competições CTF.

## Ferramentas

- **Hydra (THC-Hydra):** é uma das ferramentas mais conhecidas para quebrar senhas pela rede (ataque online). Tenta logins em dezenas de protocolos, como SSH, FTP, HTTP(S), formulários web, RDP, SMB, MySQL e Telnet. É rápida, usa várias conexões em paralelo e é flexível.
- **Medusa:** é parecida com o Hydra e tem foco em ataques paralelos, modulares e estáveis. Consegue testar vários alvos, usuários e senhas ao mesmo tempo. É considerada mais estável em alguns protocolos, mas suporta menos serviços.
- **John the Ripper (John):** quebra senhas offline. Em vez de tentar logins em um serviço, ataca hashes de senha que foram obtidos antes, como os de `/etc/shadow`, do Windows (NTLM), de arquivos ZIP ou de chaves SSH. Tem vários modos: lista de palavras (wordlist), modo incremental, regras de mutação e modo "single".
- **Ncrack:** foi criado pelo projeto Nmap e foca em autenticação de serviços de rede, como RDP, SSH, VNC, FTP e SMB. Foi pensado para auditar grandes redes e controla o ritmo das tentativas para não derrubar os serviços.
- **WPScan:** é um scanner de segurança para sites WordPress. Lista usuários, plugins e temas, aponta vulnerabilidades conhecidas usando um banco de dados próprio e também consegue testar senhas por força bruta no `wp-login.php` e no `xmlrpc.php`.
- **Patator:** é uma ferramenta modular e muito flexível, escrita em Python. Atende a muitos protocolos (SSH, FTP, HTTP, SMTP, DNS, bancos de dados etc.) e dá controle fino sobre como interpretar as respostas do servidor. Por isso é útil quando as outras ferramentas dão falsos positivos.

## Tipos de ataque de força bruta

1. **Força bruta simples:** testa todas as combinações possíveis de caracteres. Funciona contra senhas curtas, mas fica inviável com senhas longas.
2. **Ataque de dicionário:** usa listas de senhas comuns ou que já vazaram, como a famosa *rockyou.txt*.
3. **Ataque híbrido:** junta o dicionário com variações, como "senha" → "Senha123!" ou "s3nh@".
4. **Força bruta reversa:** fixa uma senha comum (por exemplo "123456") e testa ela em muitos usuários.
5. **Password spraying:** testa poucas senhas comuns em muitas contas, de forma espaçada, para não acionar o bloqueio de conta.
6. **Credential stuffing:** reaproveita pares de usuário e senha que vazaram de outros sites, aproveitando que muita gente repete a mesma senha.
7. **Ataques offline com tabelas pré-calculadas (rainbow tables):** usam tabelas de hashes já calculados para quebrar hashes sem "sal" (salt).

## Ataque em cadeia

Um ataque em cadeia é quando o invasor encadeia várias etapas ou falhas, e cada uma abre caminho para a próxima. Esse modelo é conhecido como *Cyber Kill Chain*. Exemplo típico:

1. **Reconhecimento:** usar o WPScan para descobrir os usuários de um site WordPress.
2. **Acesso inicial:** usar o Hydra ou o Patator para descobrir a senha fraca de um desses usuários.
3. **Exploração:** instalar um plugin malicioso e conseguir executar comandos no servidor.
4. **Coleta de credenciais:** extrair os hashes de senha do banco de dados ou do sistema e quebrá-los offline com o John.
5. **Movimentação lateral:** reutilizar as senhas descobertas em SSH, RDP ou SMB de outras máquinas, testando-as com o Ncrack ou o Medusa.
6. **Persistência e exfiltração:** manter o acesso e roubar os dados.

Uma falha pequena sozinha (como uma senha fraca) pode virar o comprometimento total da rede quando é combinada com outras. Por isso a defesa precisa ter várias camadas.

## Como se prevenir

**Senhas e autenticação**
- Usar senhas longas e únicas (frases-senha com 14 caracteres ou mais) e um gerenciador de senhas.
- Ativar **MFA/2FA** em todos os serviços. É a medida mais eficaz contra força bruta e credential stuffing.
- Bloquear senhas que já vazaram ou são muito comuns na hora do cadastro (por exemplo, consultando o Have I Been Pwned).
- No SSH, preferir chaves no lugar de senha e desativar o login direto como root.

**Limitar as tentativas**
- Bloquear a conta ou aumentar o tempo de espera depois de várias falhas seguidas.
- Limitar o número de tentativas por IP (rate limiting) e usar CAPTCHA nos formulários de login.
- Usar ferramentas como **Fail2Ban**, **CrowdSec** e um WAF.
- No WordPress, desativar o `xmlrpc.php` se não for usado, esconder a lista de usuários e usar plugins de proteção de login.

**Armazenamento seguro**
- Guardar as senhas com algoritmos lentos e com "sal" (salt), como **Argon2, bcrypt ou scrypt**. Isso torna os ataques offline com o John muito mais caros.

**Reduzir a superfície de ataque**
- Não expor serviços como RDP, SSH ou painéis administrativos direto na internet. Usar VPN, Zero Trust ou liberar só IPs autorizados (allowlist).
- Manter sistemas, plugins e temas atualizados.

**Monitoramento e resposta**
- Centralizar os logs (SIEM) e criar alertas para muitas falhas de login, logins vindos de lugares incomuns e padrões de password spraying.

**Quebrar a cadeia**
- Aplicar o **princípio do menor privilégio** e segmentar a rede.
- Não reutilizar senhas entre sistemas.
- Fazer pentests e auditorias regulares, usando essas mesmas ferramentas de forma autorizada, para achar os pontos fracos antes de um atacante.

**Resumo:** Hydra, Medusa, Ncrack, Patator e WPScan atacam serviços online, enquanto o John quebra hashes offline. O Kali Linux reúne todas elas. A melhor defesa combina senhas fortes, MFA, limite de tentativas, hashes seguros, monitoramento e segmentação, para que nenhuma falha isolada leve a um comprometimento em cadeia.
