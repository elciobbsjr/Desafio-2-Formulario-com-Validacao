# Formulário com validação — Desafio 2 | Programa Trilhas

Projeto desenvolvido em dupla na trilha de **Desenvolvimento Front-end** do Programa Trilhas Inova 3. A aplicação simula a inscrição de um participante e demonstra como combinar HTML semântico, CSS responsivo e validação no navegador.

## Demonstração publicada

[Acesse o formulário de demonstração](https://elciobbsjr.github.io/portfolio-trilhas/demo/formulario/index.html), hospedado no GitHub Pages do portfólio profissional.

## Funcionalidades

- Formulário responsivo de inscrição, com mensagens de erro próximas ao campo correspondente.
- Validação ao sair dos quatro campos obrigatórios e antes do envio.
- Máscaras automáticas de CPF e telefone brasileiro.
- Indicação visual e acessível de campos inválidos (`aria-invalid`), foco no primeiro erro e mensagem de status.
- Limpeza dos dados e dos avisos ao redefinir o formulário.

### Regras implementadas

| Campo | Validação |
| --- | --- |
| Nome completo | Ao menos duas partes, com letras (incluindo acentos), espaços, hífen ou apóstrofo. |
| CPF | 11 dígitos, sem sequência repetida; verificação dos dois dígitos verificadores. |
| Telefone | 10 ou 11 dígitos, incluindo DDD. |
| E-mail | Formato básico válido (usuário, @ e domínio). |

> É uma aplicação demonstrativa: não possui back-end nem armazena ou envia os dados informados. Utilize dados fictícios ao testá-la.

## Tecnologias

HTML5 · CSS3 · JavaScript (ES6+) · Git · GitHub

## Como executar

```bash
git clone https://github.com/elciobbsjr/Desafio-2-Formulario-com-Validacao.git
cd Desafio-2-Formulario-com-Validacao
```

Abra `index.html` no navegador, ou use uma extensão de servidor local, como Live Server no VS Code. Não é necessário instalar dependências.

## Estrutura

```text
index.html    # Estrutura semântica e campos
style.css     # Layout, responsividade e estados visuais
script.js     # Validação, máscaras e mensagens
assets/       # Recursos visuais
```

## Testes manuais sugeridos

1. Tente enviar o formulário vazio: os quatro campos devem indicar erro.
2. Digite um e-mail sem domínio e um CPF com todos os dígitos iguais: devem ser rejeitados.
3. Preencha os quatro campos com valores de teste válidos: a interface deve confirmar a validação.
4. Clique em **Limpar formulário**: os valores e as mensagens devem desaparecer.

## Autoria

- [Élcio B. B. Santos Jr.](https://github.com/elciobbsjr)
- [Ana Clara de Souza Silva](https://github.com/clarinha0509souza-boop)
