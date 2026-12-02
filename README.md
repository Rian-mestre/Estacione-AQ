# EstacioneAq

![React Native](https://img.shields.io/badge/React%20Native-0.74-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-SDK%2051-000020?logo=expo&logoColor=white)

Encontre, reserve e pague sua vaga de estacionamento antes mesmo de sair de casa.

App mobile com dois perfis de usuário: **motoristas**, que buscam e reservam vagas, e **donos de estacionamento**, que cadastram e gerenciam seus espaços. Projeto criado para uma avaliação do curso de Análise e Desenvolvimento de Sistemas (UNIPAR).

## Funcionalidades

### Motorista

- Busca estacionamentos por nome ou endereço, com filtro de disponibilidade
- Vê vagas livres, preço por hora e ocupação de cada estacionamento
- Reserva de 1 h a 24 h, com o valor calculado automaticamente
- Toca em **"Cheguei"** ao chegar; o dono confirma e o timer começa
- Timer com aviso nos últimos 5 minutos e tolerância de 5 minutos depois do fim
- Pode estender o tempo, com cobrança proporcional
- Histórico de reservas, com cancelamento e exclusão

### Dono de estacionamento

- Cadastra estacionamentos com endereço, número de vagas e preço por hora
- É avisado quando o motorista chega e confirma o acesso
- Painel com ocupação, reservas e receita acumulada
- Acompanha todas as reservas recebidas

## Tecnologias

- React Native 0.74 com Expo SDK 51
- React Navigation, com pilha de autenticação e abas separadas por perfil
- Context API para autenticação e estado do app
- AsyncStorage para guardar os dados no próprio aparelho (não precisa de back-end)

## Como rodar

```bash
npm install
npx expo start
```

Abra no Expo Go (Android ou iOS), em um emulador ou no navegador (tecla `w` no terminal).

## Contas de teste

O app já vem com usuários e estacionamentos de exemplo:

| Perfil | E-mail | Senha |
| --- | --- | --- |
| 🚗 Motorista | `motorista@teste.com` | `123456` |
| 🏢 Dono | `dono@teste.com` | `123456` |

**Roteiro rápido:**

1. Entre como **dono** e cadastre um estacionamento.
2. Entre como **motorista**, reserve uma vaga e toque em **Cheguei**.
3. Volte para o **dono** e confirme a chegada.
4. No **motorista**, acompanhe a reserva e o timer contando.

## Estrutura

```
src/
├── context/      autenticação e dados do app (AsyncStorage)
├── navigation/   rotas de autenticação, do motorista e do dono
├── screens/      telas de login e cadastro, do motorista (user) e do dono (owner)
├── components/   componentes de interface
└── utils/        tema (cores e espaçamentos)
```

## Autor

**Rian Rosa Miranda**, estudante de ADS na UNIPAR · [github.com/Rian-mestre](https://github.com/Rian-mestre)
