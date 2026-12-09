# RS Alerta

**Meteorologia, Alertas e Apoio Humanitário no Rio Grande do Sul**

Aplicativo Android desenvolvido como projeto acadêmico para reunir informações meteorológicas, alertas de eventos severos e informações de apoio humanitário no estado do Rio Grande do Sul.

## 1. Objetivo

O RS Alerta tem como objetivo ajudar moradores, voluntários e pessoas afetadas por situações de emergência a:

- Consultar as condições meteorológicas da sua cidade e de outros municípios do RS.
- Visualizar informações e produtos meteorológicos disponibilizados pela API do Windy.
- Receber notificações sobre tempestades, chuvas intensas e outros riscos, conforme a disponibilidade e validação das fontes de alerta.
- Encontrar pontos de coleta e entrega de doações.
- Consultar quais itens são necessários em cada ponto ou campanha.
- Cadastrar-se como voluntário.
- Encontrar contatos e orientações de emergência.

> **Escopo inicial:** somente municípios do Rio Grande do Sul. A expansão para outros estados poderá ser considerada em versões futuras.

## 2. Tecnologias

| Camada | Tecnologia |
|---|---|
| Aplicativo Android | React Native com Expo |
| Linguagem do aplicativo | TypeScript |
| Estilização | NativeWind (Tailwind CSS) |
| Backend | Node.js |
| Framework da API | Express |
| Linguagem do backend | TypeScript |
| Banco de dados | MySQL |
| Comunicação | API REST com JSON |
| Meteorologia | API do Windy, conforme produto, plano e credenciais autorizados |
| Mapas e localização | Provedor de mapas a definir |
| Notificações | Expo Notifications / serviço de push compatível |
| Hospedagem do backend | Render ou serviço equivalente |
| Versionamento | Git e GitHub |

## 3. Como o sistema funcionará

1. O usuário abre o aplicativo.
2. Na primeira utilização, informa sua cidade no Rio Grande do Sul. A localização do dispositivo poderá ser oferecida como alternativa, sempre mediante permissão.
3. O aplicativo salva a cidade escolhida e carrega as informações meteorológicas correspondentes.
4. A tela inicial apresenta temperatura, condições atuais, previsão e alertas disponíveis.
5. O usuário pode abrir o radar meteorológico e consultar outros municípios.
6. Na área de doações, consulta pontos de coleta e entrega, campanhas e necessidades informadas pelos responsáveis.
7. Quem deseja ajudar pode preencher o cadastro de voluntário.
8. O backend consulta os serviços externos autorizados, processa os dados e disponibiliza as informações ao aplicativo.
9. O banco MySQL armazena usuários, cidades, pontos, campanhas, doações, voluntários e registros necessários.

## 4. Módulos do aplicativo

### 4.1 Início e meteorologia
- Cidade selecionada.
- Temperatura atual e sensação térmica, quando disponíveis.
- Condição do tempo.
- Umidade, vento e precipitação, conforme os dados fornecidos.
- Resumo da previsão.
- Destaque para alertas ativos.

### 4.2 Radar meteorológico
- Visualização de mapas e camadas meteorológicas autorizadas pela integração Windy.
- Consulta de municípios do RS.
- Legenda e horário de atualização dos dados.
- Aviso de indisponibilidade ou atraso na atualização.

### 4.3 Alertas e panorama
- Lista de alertas meteorológicos.
- Município ou região afetada.
- Nível de severidade, período de validade e descrição.
- Panorama das condições meteorológicas do estado.
- Notificações push para alertas relevantes.

**Atenção:** não se deve presumir que qualquer produto da API do Windy forneça alertas oficiais ou notificações de tempestade. Antes da implementação, a equipe deve confirmar quais endpoints, dados, licenças e condições de uso estão disponíveis. Quando necessário, os alertas oficiais devem vir de uma fonte institucional autorizada, como órgãos de Defesa Civil. O Windy pode complementar a visualização meteorológica.

### 4.4 Doações
- Campanhas ativas.
- Categorias de itens: alimentos, água, roupas, higiene, limpeza e outros.
- Orientações sobre o que doar.
- Necessidades atualizadas por ponto de coleta.
- Informações de recebimento e entrega.

### 4.5 Pontos de coleta e entrega
- Mapa com os pontos cadastrados no RS.
- Nome, endereço, cidade e horário de funcionamento.
- Tipo de ponto: coleta, entrega, abrigo ou distribuição.
- Itens aceitos e necessidades atuais.
- Situação: ativo, temporariamente fechado ou encerrado.
- Ordenação por proximidade, quando houver permissão de localização.

Os pontos e suas necessidades precisam ser cadastrados e atualizados por usuários responsáveis ou administradores. O aplicativo não deve exibir um endereço como ponto ativo sem validação.

### 4.6 Voluntariado
- Formulário de cadastro.
- Nome, contato, cidade e disponibilidade.
- Tipos de ajuda oferecidos.
- Consentimento para uso dos dados.
- Consulta e gerenciamento dos cadastros por responsáveis autorizados.

### 4.7 Emergência
- Telefones úteis, como Defesa Civil, Bombeiros e SAMU.
- Orientações básicas de segurança.
- Links para canais oficiais.
- Aviso para procurar os serviços oficiais em situações de risco imediato.

Os números e contatos devem ser revisados com fontes oficiais antes da publicação.

## 5. Requisitos funcionais (RF)

| ID | Requisito |
|---|---|
| RF01 | O sistema deve permitir selecionar e cadastrar a cidade de referência do usuário, limitada inicialmente ao RS. |
| RF02 | O sistema deve permitir consultar as condições meteorológicas da cidade selecionada. |
| RF03 | O sistema deve permitir pesquisar e consultar outros municípios do RS. |
| RF04 | O sistema deve apresentar dados meteorológicos obtidos por meio da integração autorizada com a API do Windy. |
| RF05 | O sistema deve apresentar um radar ou mapa meteorológico com as camadas disponíveis na integração. |
| RF06 | O sistema deve listar alertas meteorológicos disponíveis, com região, descrição, severidade e validade. |
| RF07 | O sistema deve enviar notificações push sobre alertas relevantes, conforme preferências do usuário e disponibilidade da fonte. |
| RF08 | O sistema deve apresentar um panorama meteorológico do Rio Grande do Sul. |
| RF09 | O sistema deve listar campanhas de doação ativas. |
| RF10 | O sistema deve apresentar os tipos de itens aceitos e as necessidades de cada campanha ou ponto. |
| RF11 | O sistema deve exibir pontos de coleta e entrega em mapa e em lista. |
| RF12 | O sistema deve permitir filtrar pontos por cidade, tipo e categoria de doação. |
| RF13 | O sistema deve permitir ordenar pontos pela proximidade do usuário, quando houver localização autorizada. |
| RF14 | O sistema deve permitir cadastrar voluntários por meio de formulário. |
| RF15 | O sistema deve permitir consultar os contatos de emergência. |
| RF16 | O sistema deve permitir que administradores autorizados cadastrem, editem, ativem e desativem pontos de coleta. |
| RF17 | O sistema deve permitir que administradores autorizados atualizem campanhas e necessidades de doações. |
| RF18 | O sistema deve permitir que administradores autorizados revisem e gerenciem cadastros de voluntários. |
| RF19 | O sistema deve informar quando os dados meteorológicos ou de pontos estiverem indisponíveis ou desatualizados. |
| RF20 | O sistema deve armazenar no MySQL os dados persistentes necessários ao funcionamento da aplicação. |

## 6. Requisitos não funcionais (RNF)

| ID | Requisito |
|---|---|
| RNF01 | O aplicativo deve ser compatível com dispositivos Android definidos como alvo do projeto. |
| RNF02 | A interface deve ser responsiva, intuitiva e acessível, com textos legíveis e navegação simples. |
| RNF03 | O aplicativo e a API devem se comunicar por HTTPS em ambiente de produção. |
| RNF04 | O backend deve validar e sanitizar os dados recebidos. |
| RNF05 | Senhas, quando houver autenticação, devem ser armazenadas com hash seguro, nunca em texto puro. |
| RNF06 | Chaves de API e credenciais do banco não podem ser incluídas no aplicativo ou no repositório público. |
| RNF07 | O sistema deve aplicar controle de acesso às funções administrativas. |
| RNF08 | O banco de dados deve possuir relacionamentos, restrições e índices adequados. |
| RNF09 | O sistema deve tratar falhas de rede e indisponibilidade de serviços externos sem encerrar inesperadamente o aplicativo. |
| RNF10 | O backend deve registrar erros relevantes para facilitar manutenção e diagnóstico. |
| RNF11 | Dados pessoais devem ser tratados conforme a LGPD, com coleta mínima, finalidade informada e controles de acesso. |
| RNF12 | A arquitetura deve permitir adicionar novos municípios e, futuramente, outros estados sem reescrever todo o sistema. |
| RNF13 | A interface deve informar a data e hora da última atualização dos dados meteorológicos. |
| RNF14 | O sistema deve evitar apresentar dados antigos como se fossem informações em tempo real. |
| RNF15 | O código deve ser organizado em módulos, tipado com TypeScript e versionado com Git. |

## 7. Arquitetura sugerida

```text
RS-Alerta/
├── mobile/
│   ├── src/
│   │   ├── components/
│   │   ├── screens/
│   │   ├── navigation/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── contexts/
│   │   ├── types/
│   │   └── assets/
│   ├── app.json
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── middlewares/
│   │   ├── models/
│   │   ├── database/
│   │   ├── types/
│   │   └── server.ts
│   ├── package.json
│   └── tsconfig.json
│
├── database/
│   └── schema.sql
│
├── docs/
│   ├── prototipos/
│   └── diagramas/
│
├── .gitignore
└── README.md
```

### Responsabilidade de cada parte

- **mobile:** telas, navegação, formulários, mapas, notificações e consumo da API REST.
- **backend:** regras de negócio, autenticação, validação, integração com serviços externos e comunicação com o MySQL.
- **database:** estrutura e scripts de criação do banco.
- **docs:** protótipos, diagramas e documentação complementar.

## 8. Modelo inicial do banco de dados

Sugestão de tabelas para o MySQL:

| Tabela | Finalidade |
|---|---|
| usuarios | Dados básicos e credenciais dos usuários, se houver conta. |
| cidades | Municípios atendidos pelo aplicativo. |
| pontos_apoio | Pontos de coleta, entrega, abrigo ou distribuição. |
| categorias_doacao | Alimentos, água, roupas, higiene etc. |
| necessidades_ponto | Itens e quantidades necessárias em cada ponto. |
| campanhas | Campanhas de arrecadação. |
| voluntarios | Dados e disponibilidade de voluntários. |
| alertas | Alertas meteorológicos recebidos e processados. |
| preferencias_notificacao | Preferências de alertas dos usuários. |
| dispositivos | Tokens de push associados aos dispositivos, quando aplicável. |

Relacionamentos importantes:
- Uma cidade pode possuir vários pontos de apoio.
- Um ponto pode possuir várias necessidades.
- Uma categoria pode aparecer em vários pontos.
- Uma campanha pode estar associada a um ou mais pontos.
- Um usuário pode possuir preferências de notificação.
- Alertas podem ser associados a municípios ou regiões.

A estrutura definitiva deve ser refinada conforme as regras do projeto e os dados realmente disponíveis.

## 9. Sugestão de endpoints da API REST

Prefixo sugerido: `/api/v1`

| Método | Rota | Finalidade |
|---|---|---|
| GET | `/cities` | Listar municípios disponíveis. |
| GET | `/weather/:cityId` | Consultar meteorologia de uma cidade. |
| GET | `/weather/radar` | Obter informações necessárias à tela de radar. |
| GET | `/alerts` | Listar alertas ativos. |
| GET | `/alerts/:id` | Consultar detalhes de um alerta. |
| GET | `/panorama` | Consultar panorama meteorológico estadual. |
| GET | `/donation-points` | Listar pontos de coleta e entrega. |
| GET | `/donation-points/:id` | Consultar detalhes de um ponto. |
| GET | `/campaigns` | Listar campanhas ativas. |
| GET | `/volunteer-opportunities` | Consultar oportunidades de voluntariado. |
| POST | `/volunteers` | Cadastrar um voluntário. |
| GET | `/emergency-contacts` | Listar contatos de emergência. |
| POST | `/devices/push-token` | Registrar token de notificação do dispositivo. |

Rotas administrativas para criar e atualizar pontos, campanhas e alertas devem exigir autenticação e autorização.

## 10. Integração com a API do Windy

A integração deve ser realizada preferencialmente pelo backend:

```text
Aplicativo React Native
        |
        | HTTPS / JSON
        v
API Node.js + Express
        |
        | Chave mantida no servidor
        v
API do Windy
        |
        v
Dados meteorológicos
        |
        v
Aplicativo
```

Cuidados:
- Confirmar qual produto/API do Windy será utilizado.
- Verificar documentação, limites, licença, atribuição e condições de uso.
- Manter a chave em variável de ambiente no servidor.
- Não distribuir a chave dentro do aplicativo Android.
- Implementar tratamento de erros, timeout e cache quando permitido.
- Exibir a origem e o horário de atualização dos dados.
- Confirmar separadamente a fonte dos alertas oficiais. Dados de previsão ou radar não devem ser tratados automaticamente como avisos oficiais da Defesa Civil.

## 11. Variáveis de ambiente

Exemplo para o backend:

```env
PORT=3000
NODE_ENV=development

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=sua_senha
DB_NAME=rs_alerta

WINDY_API_KEY=sua_chave
```

Crie um arquivo `.env.example` com nomes de variáveis e valores fictícios. O arquivo `.env` real deve permanecer fora do Git.

## 12. Executar o projeto

Os comandos exatos dependem da configuração inicial dos projetos. Como referência:

### Backend

```bash
cd backend
npm install
npm run dev
```

### Aplicativo

```bash
cd mobile
npm install
npx expo start
```

O aplicativo poderá ser executado em um dispositivo Android ou emulador compatível. Para testar em um celular físico, o aparelho e o computador precisam conseguir acessar o servidor de desenvolvimento pela rede.

## 13. Hospedagem

Uma possibilidade para o projeto acadêmico:

- **Backend:** Render.
- **Banco MySQL:** provedor externo que ofereça MySQL gerenciado ou instância própria.
- **Aplicativo:** build Android gerado com Expo/EAS Build e instalado no dispositivo.

Atenção: não presuma que o banco MySQL será fornecido pelo mesmo serviço que hospeda o backend. Configure um provedor MySQL, endereço de conexão, usuário, senha e regras de acesso. Configure as variáveis de ambiente no painel de hospedagem.

O aplicativo Android deve apontar para a URL pública HTTPS do backend em produção, não para `localhost`.

## 14. Segurança, privacidade e confiabilidade

- Solicitar permissão de localização somente quando necessária e explicar sua finalidade.
- Permitir seleção manual da cidade caso o usuário não queira compartilhar localização.
- Coletar apenas os dados necessários para o cadastro de voluntários.
- Proteger rotas administrativas.
- Não expor tokens, senhas ou chaves no GitHub.
- Validar dados tanto no aplicativo quanto no backend.
- Exibir data e hora de atualização das informações.
- Identificar claramente informações oficiais e informações estimadas.
- Criar um processo de revisão para pontos de coleta, campanhas e contatos.
- Não depender exclusivamente do aplicativo para avisos de risco à vida: orientar usuários a acompanhar os canais oficiais de emergência.

## 15. Etapas sugeridas de desenvolvimento

1. **Planejamento:** validar requisitos, desenhar protótipos e definir responsabilidades da equipe.
2. **Estrutura:** criar repositório, aplicativo Expo, backend Express e configuração TypeScript.
3. **Banco:** criar o MySQL e as tabelas principais.
4. **API própria:** implementar cidades, pontos de doação, campanhas, voluntários e contatos.
5. **Aplicativo:** implementar seleção da cidade, navegação e telas principais.
6. **Meteorologia:** integrar e testar a API do Windy.
7. **Alertas:** definir fonte confiável, regras de severidade e notificações push.
8. **Administração:** criar funções para manter pontos, campanhas e informações atualizadas.
9. **Testes:** testar API, banco, navegação, permissões, notificações e falhas de conexão.
10. **Publicação:** hospedar o backend, configurar o banco e gerar o APK/AAB para demonstração ou distribuição.

## 16. Critérios de aceite da primeira versão

A primeira versão poderá ser considerada funcional quando:

- O usuário conseguir selecionar uma cidade do RS.
- A tela inicial apresentar dados meteorológicos obtidos pela integração.
- O usuário conseguir consultar ao menos outros municípios cadastrados.
- O mapa/lista apresentar pontos de coleta e entrega cadastrados no MySQL.
- O usuário conseguir visualizar campanhas e necessidades de doação.
- O formulário de voluntariado salvar os dados pela API.
- Os contatos de emergência estiverem disponíveis.
- O backend estiver hospedado e acessível pelo aplicativo Android.
- A equipe demonstrar o fluxo de alertas com dados de teste ou fonte autorizada, sem apresentar simulações como alertas reais.

---

**Projeto:** RS Alerta  
**Plataforma inicial:** Android  
**Abrangência:** Rio Grande do Sul, Brasil  
**Objetivo:** Meteorologia, prevenção e apoio humanitário.
