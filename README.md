# Portfólio · Guilherme Fusuma

Meu portfólio pessoal: desenvolvimento de software com foco em nuvem e AWS.

🌐 **Site:** [guifusuma.com.br](https://guifusuma.com.br)

## Sobre o projeto

Site estático, em português, que apresenta minhas especialidades, experiências, conquistas e como entrar em contato. O layout é responsivo e acompanha o tema claro/escuro do sistema.

| Página | Arquivo | Conteúdo |
| --- | --- | --- |
| Início | `index.html` | Apresentação, destaques e chamada para contato |
| Especialidades | `expertise.html` | Tecnologias e áreas de atuação |
| Experiências | `experiencias.html` | Trajetória, conquistas e projetos |
| Sobre | `about.html` | Quem eu sou |

## Tecnologias

- HTML5 e CSS3 puros, sem framework e sem etapa de build
- Fonte [Inter](https://fonts.google.com/specimen/Inter) e Instrument Serif, via Google Fonts
- Hospedagem na AWS: **S3** (arquivos) + **CloudFront** (CDN e HTTPS)
- Deploy automático com **GitHub Actions**, autenticado na AWS via **OIDC** (sem chaves de acesso salvas no repositório)

## Estrutura

```
.
├── index.html
├── expertise.html
├── experiencias.html
├── about.html
├── static/
│   ├── css/styles.css
│   └── imgs/
└── .github/workflows/deploy.yml
```

## Rodando localmente

Não há dependências. Basta servir a pasta com qualquer servidor estático:

```bash
python3 -m http.server 8000
```

Depois abra <http://localhost:8000>.

## Deploy

A cada push na branch `main`, o workflow [`deploy.yml`](.github/workflows/deploy.yml):

1. faz o checkout do código;
2. assume uma role da AWS via OIDC;
3. sincroniza os arquivos com o bucket S3 (`aws s3 sync --delete`, ignorando `README.md` e arquivos `.git*`);
4. invalida o cache do CloudFront (`/*`) para publicar a nova versão.

O workflow usa estas **variáveis do repositório** (Settings → Secrets and variables → Actions → Variables):

| Variável | Descrição |
| --- | --- |
| `AWS_ROLE_ARN` | ARN da role IAM assumida pelo GitHub Actions via OIDC |
| `S3_BUCKET` | Nome do bucket S3 que hospeda o site |
| `CLOUDFRONT_DISTRIBUTION_ID` | ID da distribuição do CloudFront |

## Contato

- LinkedIn: [guilherme-kenji-fusuma](https://www.linkedin.com/in/guilherme-kenji-fusuma-699a61277/)
- GitHub: [@GuilhermeFusuma](https://github.com/GuilhermeFusuma)
- E-mail: guilherme.kfusuma@gmail.com
