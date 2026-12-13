# Bico API

O Bico API é o backend REST da plataforma que conecta clientes a prestadores de serviços. É escrito em Go e usa o Firebase como infraestrutura: **Cloud Firestore** para persistência e **Firebase Authentication** para credenciais.

## Tecnologias

- **Linguagem:** Go (Golang)
- **Banco de dados:** Google Cloud Firestore (NoSQL)
- **Autenticação:** Firebase Authentication (JWT)
- **Geocodificação:** BrasilAPI (`https://brasilapi.com.br/api/cep/v2/{cep}`)
- **Armazenamento de imagens:** disco local (pasta `./uploads`, configurável por `UPLOAD_DIR`)

## Conexão com o Firebase

O backend acessa o Firebase com o SDK Admin, autenticado pela conta de serviço em `serviceAccountKey.json`. O caminho é relativo ao diretório de execução (`config.InitFirebase` chamado em `main.go`); rodando `go run .`/`make run` na raiz, é o arquivo da raiz.

- **De onde vem:** Console do Firebase → Configurações do projeto → Contas de serviço → gerar nova chave privada.
- **Projeto fixo no código:** além da chave, o `ProjectID` está fixo em `internal/config/firebase.go` (`bico-23171`). Apontar para outro projeto exige alterar o código, não só trocar o arquivo.
- **No projeto Firebase** é preciso ter o Firestore criado e o provedor **E-mail/senha** habilitado no Authentication — `POST /clientes` e `POST /prestadores` criam usuário com e-mail e senha.
- **Testes de integração** (`test/integration`) usam essa mesma chave e operam no projeto real, criando e apagando usuários.

## Autenticação

A maioria das rotas é protegida pelo middleware `Auth`. Envie o token JWT do Firebase no header:

```http
Authorization: Bearer <SEU_TOKEN_JWT>
```

- O middleware valida o token com `VerifyIDToken`.
- O UID do usuário autenticado fica disponível no contexto (`userUID`).
- Nas rotas do próprio usuário, **o UID vem do token** — não é necessário (nem aceito) enviar o ID no corpo/URL.
- Sem token, formato inválido ou token expirado: **401 Unauthorized** com mensagem em texto puro.

Rotas **públicas** (sem token): `POST /clientes`, `POST /prestadores` e `GET /uploads/<arquivo>` (leitura das imagens). Todas as demais exigem autenticação.

## Convenções da API

- Formato: `application/json`.
- O UID do Firebase é o ID do documento nas coleções `clientes` e `prestadores`.
- Erros usam `http.Error`, portanto o corpo é **texto puro** (não JSON).
- Datas são serializadas no padrão RFC 3339 (ex.: `YYYY-MM-DDTHH:MM:SSZ`).

## Modelos de domínio (Firestore)

### `UserBase` (campos comuns a cliente e prestador)

| Campo | Tipo | Firestore | Descrição |
|---|---|---|---|
| `id` | string | — | UID do Firebase (não é salvo como campo) |
| `nome` | string | `nome` | Nome do usuário |
| `cpf` | string | `cpf` | CPF |
| `cep` | string | `cep` | CEP usado para geocodificação |
| `lat` | float64 | `lat` | Latitude |
| `lng` | float64 | `lng` | Longitude |
| `email` | string | `email` | E-mail |

### `Cliente`

Além de `UserBase`:

| Campo | Tipo | Firestore |
|---|---|---|
| `numero` | string | `numero` |
| `complemento` | string | `complemento` |
| `fotoPerfil` | string | `fotoPerfil` (URL da imagem) |
| `favoritos` | []string | `favoritos` (UIDs de prestadores) |

### `Prestador`

Além de `UserBase`:

| Campo | Tipo | Firestore |
|---|---|---|
| `telefone` | string | `telefone` |
| `username` | string | `username` |
| `tiposServico` | []string | `tiposServico` |
| `localAtuacao` | string | `localAtuacao` |
| `fotoPerfil` | string | `fotoPerfil` |
| `fotoPaginaPerfil` | string | `fotoPaginaPerfil` |
| `fotosServicos` | []string | `fotosServicos` |
| `sobre` | string | `sobre` |
| `notaMedia` | float64 | `notaMedia` |
| `avaliacoes` | []Avaliacao | `avaliacoes` |

### `Avaliacao`

| Campo | Tipo | Descrição |
|---|---|---|
| `nome` | string | Nome do cliente que avaliou |
| `nota` | int | Nota de **0 a 5** |
| `comentario` | string | Comentário |
| `data` | timestamp | Data/hora da avaliação |

## Endpoints

### Resumo

| Método | Rota | Auth | Recebe | Devolve |
|---|---|---|---|---|
| POST | `/clientes` | Não | `CriarClienteDTO` (JSON) | Cliente criado (201) |
| GET | `/clientes` | Sim | — | Cliente autenticado (200) |
| PUT | `/clientes` | Sim | `AtualizarClienteDTO` (JSON, substituição) | Status (200) |
| DELETE | `/clientes` | Sim | — | Status (200) |
| PUT | `/clientes/favoritos?id=` | Sim | Query `id` | Status (200) |
| GET | `/clientes/favoritos` | Sim | — | `{ "favoritos": [PrestadorPublicoDTO] }` |
| DELETE | `/clientes/favoritos?id=` | Sim | Query `id` | Status (200) |
| PUT | `/clientes/avaliacoes` | Sim | `AdicionarAvaliacaoDTO` (JSON) | Status (200) |
| PUT | `/clientes/email?email=` | Sim | Query `email` | Status (200) |
| POST | `/prestadores` | Não | `CriarPrestadorDTO` (JSON) | Prestador criado (201) |
| GET | `/prestadores` | Sim | — | Prestador autenticado (200) |
| PUT | `/prestadores` | Sim | `AtualizarPrestadorDTO` (JSON, substituição) | Status (200) |
| DELETE | `/prestadores` | Sim | — | Status (200) |
| GET | `/prestadores/busca` | Sim | Query params | `[PrestadorPublicoDTO]` |
| PUT | `/prestadores/email?email=` | Sim | Query `email` | Status (200) |
| POST | `/uploads` | Sim | `multipart/form-data` (`file`) | `{ "url": "..." }` (201) |
| GET | `/uploads/<arquivo>` | Não | — | Imagem |

---

## Clientes

### 1. Criar cliente

`POST /clientes` — **público**

Cria o usuário no Firebase Auth, geocodifica o CEP e salva o documento na coleção `clientes`.

**Recebe (JSON) — `CriarClienteDTO`:**

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `nome` | string | sim | Nome do cliente |
| `cpf` | string | sim | CPF |
| `cep` | string | sim | CEP (usado para buscar latitude/longitude) |
| `email` | string | sim | E-mail (usado no Firebase Auth) |
| `senha` | string | sim | Senha (usada apenas no Firebase Auth) |
| `numero` | string | não | Número do endereço |
| `complemento` | string | não | Complemento do endereço |

```json
{
  "nome": "string",
  "cpf": "string",
  "cep": "string",
  "email": "string",
  "senha": "string",
  "numero": "string",
  "complemento": "string"
}
```

**Devolve:** `201 Created` com o `Cliente` criado:

```json
{
  "id": "<uid>",
  "nome": "string",
  "cpf": "string",
  "cep": "string",
  "lat": 0,
  "lng": 0,
  "email": "string",
  "numero": "string",
  "complemento": "string",
  "fotoPerfil": "",
  "favoritos": []
}
```

**Erros:** `400` JSON inválido; `500` falha ao geocodificar o CEP, criar o usuário ou salvar no Firestore.

---

### 2. Buscar cliente autenticado

`GET /clientes` — **requer token**

**Recebe:** nada (o UID vem do token).

**Devolve:** `200 OK` com o `Cliente` do usuário autenticado (mesmo formato acima).

**Erros:** `401` token ausente/inválido; `404` cliente não encontrado.

---

### 3. Atualizar cliente

`PUT /clientes` — **requer token**

**Substituição**: envie o objeto completo. Campos não enviados são gravados como vazios, e campos enviados como `""` também apagam o valor. Se `cep` vier preenchido, as coordenadas são recalculadas.

> Exceção: `fotoPerfil` é opcional. Se o campo **não** for enviado, a foto atual é mantida; se for enviado como `""`, ela é removida.

**Recebe (JSON) — `AtualizarClienteDTO`:**

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `nome` | string | sim | Nome |
| `cpf` | string | sim | CPF |
| `cep` | string | sim | CEP (dispara nova geocodificação) |
| `numero` | string | não | Número |
| `complemento` | string | não | Complemento |
| `fotoPerfil` | string | não | URL da foto de perfil (use o retorno de `POST /uploads`) |

```json
{
  "nome": "string",
  "cpf": "string",
  "cep": "string",
  "numero": "string",
  "complemento": "string",
  "fotoPerfil": "https://exemplo.com/uploads/<uuid>.jpg"
}
```

**Devolve:** `200 OK`

```json
{ "status": "Cliente atualizado com sucesso" }
```

**Erros:** `400` JSON inválido ou campo obrigatório vazio (`nome`, `cpf`, `cep`); `401` token; `404` cliente não encontrado; `500` falha ao geocodificar ou salvar.

---

### 4. Deletar cliente

`DELETE /clientes` — **requer token**

Remove o documento da coleção `clientes` e a conta no Firebase Auth.

**Recebe:** nada.

**Devolve:** `200 OK`

```json
{ "status": "Cliente deletado com sucesso" }
```

**Erros:** `401` token; `500` falha ao deletar no Firestore ou no Auth.

---

### 5. Adicionar favorito

`PUT /clientes/favoritos?id=<prestadorID>` — **requer token**

Adiciona o UID do prestador ao array `favoritos` do cliente (sem duplicar, via `ArrayUnion`).

**Recebe:** query param `id` (UID do prestador).

**Devolve:** `200 OK`

```json
{ "status": "Favorito adicionado com sucesso" }
```

**Erros:** `400` `id` não fornecido; `401` token; `500` falha ao atualizar.

---

### 6. Listar favoritos

`GET /clientes/favoritos` — **requer token**

Busca os documentos dos prestadores favoritados e devolve o perfil público de cada um.

**Recebe:** nada.

**Devolve:** `200 OK`

```json
{
  "favoritos": [
    {
      "id": "<uid>",
      "nome": "string",
      "telefone": "string",
      "tiposServico": [],
      "notaMedia": 0,
      "email": "string",
      "localAtuacao": "string",
      "username": "string",
      "fotoPerfil": "string",
      "fotoPaginaPerfil": "string",
      "fotosServicos": [],
      "sobre": "string",
      "totalAvaliacoes": 0,
      "avaliacoes": [],
      "distanciaKm": 0
    }
  ]
}
```

**Erros:** `401` token; `500` falha ao buscar cliente ou prestadores.

---

### 7. Deletar favorito

`DELETE /clientes/favoritos?id=<prestadorID>` — **requer token**

Remove o UID do prestador do array `favoritos` (`ArrayRemove`).

**Recebe:** query param `id`.

**Devolve:** `200 OK`

```json
{ "status": "Favorito removido com sucesso" }
```

**Erros:** `400` `id` não fornecido; `401` token; `500` falha ao atualizar.

---

### 8. Adicionar avaliação

`PUT /clientes/avaliacoes` — **requer token**

Registra a avaliação do cliente autenticado em um prestador. O nome do avaliador é obtido do documento do cliente (não do corpo). A `notaMedia` do prestador é recalculada.

**Recebe (JSON) — `AdicionarAvaliacaoDTO`:**

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `prestadorID` | string | sim | UID do prestador avaliado |
| `nota` | int | sim | Nota de **0 a 5** |
| `comentario` | string | não | Comentário |

```json
{
  "prestadorID": "<uid>",
  "nota": 0,
  "comentario": "string"
}
```

**Devolve:** `200 OK`

```json
{ "status": "Avaliacao adicionada com sucesso" }
```

**Erros:** `400` JSON inválido, `prestadorID` vazio ou nota fora de 0–5; `401` token; `500` falha ao buscar cliente/prestador ou salvar a avaliação.

---

### 9. Alterar e-mail do cliente

`PUT /clientes/email?email=<novoEmail>` — **requer token**

Atualiza o e-mail no Firebase Auth e no Firestore. Se a atualização no Firestore falhar, tenta reverter o e-mail no Auth.

**Recebe:** query param `email`.

**Devolve:** `200 OK`

```json
{ "status": "Email alterado com sucesso" }
```

**Erros:** `400` e-mail não fornecido; `401` token; `500` falha no Auth/Firestore/rollback.

---

## Prestadores de Serviço

### 1. Criar prestador

`POST /prestadores` — **público**

Cria o usuário no Firebase Auth, geocodifica o CEP e salva o documento na coleção `prestadores`. As fotos de serviço começam como lista vazia.

**Recebe (JSON) — `CriarPrestadorDTO`:**

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `nome` | string | sim | Nome |
| `telefone` | string | sim | Telefone de contato |
| `cpf` | string | sim | CPF |
| `cep` | string | sim | CEP (usado para latitude/longitude) |
| `email` | string | sim | E-mail (Firebase Auth) |
| `senha` | string | sim | Senha (apenas Firebase Auth) |
| `username` | string | sim | Nome de usuário público |
| `tiposServico` | []string | sim | Tipos de serviço |
| `localAtuacao` | string | sim | Local de atuação |

```json
{
  "nome": "string",
  "telefone": "string",
  "cpf": "string",
  "cep": "string",
  "email": "string",
  "senha": "string",
  "username": "string",
  "tiposServico": [],
  "localAtuacao": "string"
}
```

**Devolve:** `201 Created` com o `Prestador` criado (sem `senha`):

```json
{
  "id": "<uid>",
  "nome": "string",
  "cpf": "string",
  "cep": "string",
  "lat": 0,
  "lng": 0,
  "email": "string",
  "telefone": "string",
  "username": "string",
  "tiposServico": [],
  "localAtuacao": "string",
  "fotoPerfil": "string",
  "fotoPaginaPerfil": "string",
  "fotosServicos": [],
  "sobre": "string",
  "notaMedia": 0,
  "avaliacoes": null
}
```

**Erros:** `400` JSON inválido; `500` falha ao geocodificar, criar usuário ou salvar.

---

### 2. Buscar prestador autenticado

`GET /prestadores` — **requer token**

**Recebe:** nada (UID do token).

**Devolve:** `200 OK` com o `Prestador` autenticado (mesmo formato acima).

**Erros:** `401` token; `404` prestador não encontrado.

---

### 3. Atualizar prestador

`PUT /prestadores` — **requer token**

**Substituição**: envie o objeto completo. Campos não enviados são gravados como vazios, e campos enviados como `""` também apagam o valor. Se `cep` vier preenchido, o backend geocodifica novamente.

**Recebe (JSON) — `AtualizarPrestadorDTO`:**

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `nome` | string | sim | Nome |
| `telefone` | string | sim | Telefone de contato |
| `cpf` | string | sim | CPF |
| `tiposServico` | []string | sim | Tipos de serviço (ao menos 1) |
| `localAtuacao` | string | sim | Local de atuação |
| `username` | string | sim | Username |
| `cep` | string | sim | CEP (dispara geocodificação) |
| `fotoPerfil` | string | não | URL da foto de perfil |
| `fotoPaginaPerfil` | string | não | URL da foto da página |
| `fotosServicos` | []string | não | URLs das fotos de serviços |
| `sobre` | string | não | Texto de apresentação |

```json
{
  "nome": "string",
  "telefone": "string",
  "cpf": "string",
  "tiposServico": [],
  "localAtuacao": "string",
  "username": "string",
  "cep": "string",
  "fotoPerfil": "string",
  "fotoPaginaPerfil": "string",
  "fotosServicos": [],
  "sobre": "string"
}
```

**Devolve:** `200 OK`

```json
{ "status": "Prestador atualizado com sucesso" }
```

**Erros:** `400` JSON inválido ou campo obrigatório vazio (`nome`, `telefone`, `cpf`, `cep`, `username`, `localAtuacao`, `tiposServico`); `401` token; `404` prestador não encontrado; `500` falha ao geocodificar/salvar.

---

### 4. Deletar prestador

`DELETE /prestadores` — **requer token**

Remove o documento da coleção `prestadores` e a conta no Firebase Auth.

**Recebe:** nada.

**Devolve:** `200 OK`

```json
{ "status": "Prestador deletado com sucesso" }
```

**Erros:** `401` token; `500` falha ao deletar.

---

### 5. Buscar prestadores

`GET /prestadores/busca` — **requer token**

Retorna uma lista pública de prestadores. A busca é textual e não depende de correspondência exata: o termo é comparado, sem acentos e sem diferenciar maiúsculas, como trecho de `username`, `nome`, `tiposServico`, `localAtuacao` e `sobre`.

- **Com `termo`:** devolve quem contém o termo e ordena pelos melhores avaliados (nota ponderada, descrita abaixo).
- **Sem `termo`:** devolve todos os prestadores, também ordenados pelos melhores avaliados.
- **Com `busca=proximos`:** filtra pelo raio e ordena do mais próximo para o mais distante.

A ordenação padrão usa a **nota ponderada** (média bayesiana): uma nota isolada não supera uma nota alta sustentada por muitas avaliações. O desempate é pelo total de avaliações e depois pelo nome. Prestadores sem avaliação ficam no fim.

**Recebe (query params) — `BuscarPrestadorDTO`:**

| Param | Tipo | Padrão | Descrição |
|---|---|---|---|
| `termo` | string | — | Busca por trecho em username, nome, tipos de serviço, local de atuação e sobre |
| `tipo` | string | — | Filtro por um tipo de serviço (`array-contains`) |
| `inicio` | int | `0` | Offset da paginação (aplicado depois da ordenação) |
| `limite` | int | `20` | Itens por página (máximo `100`) |
| `busca` | string | — | Use `proximos` para busca por distância |
| `raio` | float | `10` | Raio em km (somente com `busca=proximos`) |

Exemplos:

```http
GET /prestadores/busca?termo=eletricista&inicio=0&limite=20
Authorization: Bearer <token>
```

```http
GET /prestadores/busca?termo=jose&tipo=eletricista
Authorization: Bearer <token>
```

```http
GET /prestadores/busca?busca=proximos&raio=<raio>&inicio=0&limite=20
Authorization: Bearer <token>
```

> Em `busca=proximos`, o cliente é identificado pelo **UID do token**; o cliente precisa ter `lat`/`lng` (obtidos no cadastro via CEP). Na busca padrão a localização é opcional: se existir, apenas preenche `distanciaKm`; se não existir, o campo fica `0` e a busca funciona normalmente.

**Devolve:** `200 OK` com um array de `PrestadorPublicoDTO`:

```json
[
  {
    "id": "<uid>",
    "nome": "string",
    "telefone": "string",
    "tiposServico": [],
    "notaMedia": 0,
    "email": "string",
    "localAtuacao": "string",
    "username": "string",
    "fotoPerfil": "string",
    "fotoPaginaPerfil": "string",
    "fotosServicos": [],
    "sobre": "string",
    "totalAvaliacoes": 0,
    "avaliacoes": [
      {
        "nome": "string",
        "nota": 0,
        "comentario": "string",
        "data": "<timestamp RFC 3339>"
      }
    ],
    "distanciaKm": 0
  }
]
```

> `distanciaKm` é preenchido sempre que o cliente autenticado e o prestador têm `lat`/`lng` cadastrados — inclusive na busca padrão, que **continua ordenada pelos melhores avaliados**. Fica `0` apenas quando a localização de um dos dois é desconhecida (por exemplo, quando quem chama a busca não tem documento na coleção `clientes`) ou quando as coordenadas são iguais.

**Erros:** `400` `inicio`/`limite`/`raio` inválidos, `busca=proximos` sem localização do cliente; `401` token; `500` falha na consulta.

---

### 6. Alterar e-mail do prestador

`PUT /prestadores/email?email=<novoEmail>` — **requer token**

Atualiza o e-mail no Firebase Auth e no Firestore. Se o Firestore falhar, tenta reverter o Auth.

**Recebe:** query param `email`.

**Devolve:** `200 OK`

```json
{ "status": "Email alterado com sucesso" }
```

**Erros:** `400` e-mail não fornecido; `401` token; `500` falha no Auth/Firestore/rollback.

---

## Upload de imagens

As imagens são gravadas no disco do próprio servidor e servidas por URL. O upload exige autenticação; a leitura **não** exige, porque `<img src>` não envia o header `Authorization` — a proteção é o nome aleatório (não enumerável) do arquivo.

**Configuração (variáveis de ambiente):**

| Variável | Padrão | Descrição |
|---|---|---|
| `UPLOAD_DIR` | `./uploads` | Pasta onde os arquivos são salvos |
| `PUBLIC_BASE_URL` | inferida da requisição | Base usada para montar a URL devolvida (ex.: `https://maquina.tailnet.ts.net`) |

> Sem `PUBLIC_BASE_URL`, a URL é montada a partir do host da requisição. Requisições HTTPS (inclusive via Tailscale Funnel, por `X-Forwarded-Proto` ou host `.ts.net`) geram URL `https://`.

### 1. Enviar imagem

`POST /uploads` — **requer token**

**Recebe:** `multipart/form-data` com o campo `file`.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `file` | arquivo | sim | Imagem jpg, png, webp ou gif, até **8 MB** |

O formato é validado pelo conteúdo real do arquivo (não pela extensão); SVG é rejeitado.

```http
POST /uploads
Authorization: Bearer <SEU_TOKEN_JWT>
Content-Type: multipart/form-data; boundary=...
```

```bash
curl -X POST http://localhost:8080/uploads \
  -H "Authorization: Bearer <SEU_TOKEN_JWT>" \
  -F "file=@foto.jpg"
```

**Devolve:** `201 Created`

```json
{ "url": "http://localhost:8080/uploads/<uuid>.jpg" }
```

Use a URL devolvida em `fotoPerfil` no `PUT /clientes` (foto do cliente) ou em `fotoPerfil`, `fotoPaginaPerfil` e `fotosServicos` no `PUT /prestadores` (a criação dos usuários não recebe fotos, então o fluxo é criar → enviar imagem → atualizar).

**Erros:** `400` campo `file` ausente, formulário multipart inválido ou formato não suportado; `401` token ausente/inválido; `413` arquivo acima de 8 MB; `500` falha ao salvar em disco.

### 2. Ler imagem

`GET /uploads/<arquivo>` — **público**

Serve o arquivo salvo em `UPLOAD_DIR`. Responde com `Cache-Control` longo e `X-Content-Type-Options: nosniff`; listagem de diretório não é exposta.

**Erros:** `404` arquivo inexistente.

---

## DTOs de resposta

### `PrestadorPublicoDTO`

Usado em `GET /prestadores/busca` e `GET /clientes/favoritos`.

| Campo | Tipo |
|---|---|
| `id` | string |
| `nome` | string |
| `telefone` | string |
| `tiposServico` | []string |
| `notaMedia` | float64 |
| `email` | string |
| `localAtuacao` | string |
| `username` | string |
| `fotoPerfil` | string |
| `fotoPaginaPerfil` | string |
| `fotosServicos` | []string |
| `sobre` | string |
| `totalAvaliacoes` | int |
| `avaliacoes` | []Avaliacao |
| `distanciaKm` | float64 |
