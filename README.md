# Mega Números

<p align="left">
  <img src="https://img.shields.io/badge/Linguagem-HTML-0088FF?style=flat-square" alt="Linguagem HTML" />
  <img src="https://img.shields.io/badge/Licenca-MIT-0D1117?style=flat-square" alt="Licenca MIT" />
  <img src="https://img.shields.io/badge/Release-v1.0.0-0088FF?style=flat-square" alt="Release v1.0.0" />
  <a href="https://edvan.org/projetos/projeto/meganumeros/" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/badge/Demo-Online-0D1117?style=flat-square" alt="Demonstracao ao Vivo" /></a>
</p>

Utilitario web rapido e objetivo que gera combinacoes unicas de 6 dezenas ordenadas entre 01 e 60, com historico instantaneo na sessao e copia rapida da sequencia sorteada.

---

## Funcionalidades

- Geracao de 6 dezenas unicas ordenadas crescentemente entre 01 e 60 (`generateRandomNumbers`).
- Historico imediato de combinacoes geradas durante a sessao (`addHistoryItem`).
- Copia rapida da sequencia para a area de transferencia com um clique.
- Execucao instantanea em arquivo unico (`index.html`), sem cadastros nem dependencias externas.

---

## Tecnologias

| Tecnologia | Papel no Projeto |
| :--- | :--- |
| **HTML5** | Interface direta de sorteio e lista de historico |
| **CSS3** | Visual responsivo e legibilidade de dezenas |
| **JavaScript** | Sorteio sem repeticao, ordenacao e Clipboard API |

---

## Estrutura do Projeto

```text
Mega-Numeros/
├── index.html
├── LICENSE
└── README.md
```

---

## Como Executar Localmente

1. Clone o repositorio ou baixe o pacote ZIP da Release `v1.0.0`:

```bash
git clone https://github.com/Edvan-Pinheiro/Mega-Numeros.git
cd Mega-Numeros
```

2. Abra o arquivo `index.html` diretamente no navegador ou inicie um servidor HTTP local:

```bash
python3 -m http.server 8000
```

3. Acesse `http://localhost:8000` no navegador.

---

## Demonstracao ao Vivo

- **Aplicacao / Demo:** [https://edvan.org/projetos/projeto/meganumeros/](https://edvan.org/projetos/projeto/meganumeros/)
- **Pagina do Projeto:** [https://edvan.org/projetos/mega-numeros/](https://edvan.org/projetos/mega-numeros/)
- **Portfolio Oficial:** [edvan.org](https://edvan.org)

---

## Licenca

Distribuido sob a licenca **MIT**. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

Desenvolvido por **[Edvan Pinheiro](https://edvan.org)** · [oi.edvan.org](https://oi.edvan.org) · [contato@edvan.org](mailto:contato@edvan.org)
