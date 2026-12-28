<p align="center">
  <img src=".github/banner.svg" alt="Downloads — Cia do Médico" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20e%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <a href="https://github.com/technologyservicesia-center/downloads/releases"><img src="https://img.shields.io/badge/GitHub-Releases-6D28D9?logo=github&logoColor=white" alt="Releases"></a>
</p>

<p align="center">
  <strong>Programas da Cia do Médico para Windows:</strong> GCC Finance (antigo Financeiro) e GCC Produção (antigo Repasses de Convênios) — baixe, extraia e use.
</p>

<div align="center">

<img src="imagens/logo.png" alt="Cia do Médico" width="320">

[![Baixar o GCC Finance](https://img.shields.io/badge/Baixar-GCC%20Finance%20v2.0.64-1F5FD1?style=for-the-badge&logo=windows)](https://github.com/technologyservicesia-center/downloads/releases/download/financeiro-v2.0.64/CiaDoMedico-Financeiro-v2.0.64.zip)
&nbsp;
[![Baixar o GCC Produção](https://img.shields.io/badge/Baixar-GCC%20Produ%C3%A7%C3%A3o%20v1.2.53-059669?style=for-the-badge&logo=windows)](https://github.com/technologyservicesia-center/downloads/releases/download/convenios-v1.2.53/CiaDoMedico-Repasses-v1.2.53.zip)

<sub>Windows 10 ou 11 · cerca de 60 MB cada · todas as versões em <a href="https://github.com/technologyservicesia-center/downloads/releases">Releases</a></sub>

</div>

---

## Sumário

- [Como baixar e instalar](#como-baixar-e-instalar)
- [Primeiro acesso](#primeiro-acesso)
- [GCC Finance](#gcc-finance)
- [GCC Produção](#gcc-produção)
- [Atualizações](#atualizações)
- [Problemas comuns](#problemas-comuns)

---

## Como baixar e instalar

Os dois programas instalam do mesmo jeito. Não precisa de instalador nem de permissão de administrador.

1. **Baixe** o programa no botão lá em cima (ou em [Releases](https://github.com/technologyservicesia-center/downloads/releases)). Vem um arquivo `.zip`.
2. **Extraia** o zip: clique com o botão direito no arquivo → **Extrair tudo…** → escolha uma pasta fixa, por exemplo `Documentos`.
   > Não abra o programa de dentro do zip nem deixe na pasta Downloads (ela costuma ser limpa).
3. Abra a pasta extraída e dê **dois cliques** no programa:
   - GCC Finance: `CiaDoMedico.Financeiro.exe`
   - GCC Produção: `CiaDoMedico.Repasses.exe`
4. **(Opcional)** Para ter o atalho na área de trabalho: botão direito no `.exe` → **Mostrar mais opções** → **Enviar para** → **Área de trabalho (criar atalho)**.

> Deixe o arquivo `servidor.txt` na mesma pasta do `.exe`: é ele que diz ao programa onde fica o servidor da clínica.

---

## Primeiro acesso

1. Entre com o **usuário e a senha** que o administrador passou.
2. No primeiro login, o sistema pede para você **criar a sua senha** (mínimo de 8 caracteres).
3. Pronto: da próxima vez é só abrir o programa e entrar.

<div align="center">
<img src="imagens/01-login.png" alt="Tela de login do GCC Finance" width="720">
</div>

> Não tem usuário? Peça a um administrador: ele cria em **Administração › Usuários** (GCC Finance).

---

## GCC Finance

Substitui as planilhas do financeiro: lançamento das despesas e receitas do dia a dia, painel do mês, DRE, DFC (fluxo de caixa) e a visão de receitas, despesas, lucro e margem.

O menu fica no topo: **Visão geral** (Painel, DRE e DFC), **Lançamentos**, **Cadastros**, **Usuários** e **Meu perfil**.

> As telas abaixo usam **dados de teste** (nomes e valores fictícios).

### Painel

Receita, despesa paga, lucro, EBITDA e contas vencidas do mês; abre no mês anterior; gráfico dos últimos 12 meses com a margem de cada mês; contas a pagar vencidas e próximas (marque como pago direto ali); despesas por unidade e por tipo e receitas por origem. **Clique em qualquer número** para ver os lançamentos que formam aquele valor. Use ◀ ▶ para trocar o mês.

![Painel](imagens/02-painel.png)

### DRE

O resultado do que foi **produzido**, mês a mês, com tudo que foi lançado, pago ou a pagar: receita bruta, impostos, médicos, **margem de contribuição**, pessoal, despesas fixas e variáveis, **EBITDA**, lucro líquido e as margens. Abre no mês anterior; em **Este mês + próximos**, segue pelos meses já lançados. Obra e equipamentos ficam só na DFC. **Clique numa linha** para ver os lançamentos.

![DRE](imagens/04-dre.png)

### DFC — fluxo de caixa

Só o que **entrou e saiu de verdade**: o que já foi recebido e pago, pela data. Mostra o caixa das operações, os investimentos, as receitas e despesas financeiras e, no fim, a **geração de caixa** do período. Abre no mês anterior. Conta a pagar ou a receber só entra depois de marcada como paga ou recebida. Também abre os lançamentos ao clicar e exporta para o Excel.

![DFC](imagens/08-dfc.png)

### Lançamentos

A lista de despesas e receitas (substitui a aba **Dados** da planilha), com busca e filtros por período, tipo, situação, unidade, tipo de despesa e conta. A caixinha **Pago** marca e desmarca na hora. Também dá para **importar a planilha do Excel** de uma vez e **exportar** a lista.

![Lançamentos](imagens/05-lancamentos.png)

Para lançar, use **Nova despesa** ou **Nova receita**. A **data** é o dia em que foi (ou vai ser) pago — é por ela que os relatórios organizam. Para contas fixas, use **Repetir nos próximos meses**; para lançar várias seguidas, **Salvar e lançar outra**.

![Nova despesa](imagens/06-nova-despesa.png)

### Cadastros

Unidades, contas bancárias, tipos de despesa e origens de receita ficam em telas separadas, e qualquer usuário pode incluir, editar ou excluir. Em cada tipo de despesa você escolhe em que linha da DRE ele entra.

![Tipos de despesa](imagens/07-tipos-de-despesa.png)

---

## GCC Produção

Gestão do faturamento por convênio: importação das guias (XML TISS), bruto, impostos, repasses médicos, insumos e o resultado real da clínica, com fechamento por médico.

<div align="center">
<img src="imagens/convenios-login.png" alt="Tela de login do GCC Produção" width="720">
</div>

> Este sistema já está em uso com dados reais da clínica, por isso só a tela de entrada aparece aqui.

---

## Atualizações

Os programas se atualizam sozinhos: ao abrir, eles conferem se existe versão nova e, se tiver, baixam, instalam e reabrem. Também dá para conferir na hora em **Meu perfil › Verificar atualização**.

Só precisa baixar de novo por aqui se for instalar num computador novo.

---

## Problemas comuns

<details>
<summary><b>O Windows mostrou "O Windows protegeu o computador"</b></summary>

O programa ainda não tem assinatura digital, então o Windows avisa na primeira vez. Clique em **Mais informações** → **Executar assim mesmo**.
</details>

<details>
<summary><b>O programa não abre (nada acontece) ou aparece "Smart App Control bloqueou"</b></summary>

O **Controle Inteligente de Aplicativos** do Windows 11 bloqueia programas sem assinatura digital. Fale com o suporte de TI da clínica para liberar o programa nesse computador.
</details>

<details>
<summary><b>"Não foi possível conectar ao servidor"</b></summary>

Confira a internet e se o arquivo `servidor.txt` está na mesma pasta do `.exe`. Se continuar, avise o suporte.
</details>

<details>
<summary><b>Esqueci a senha</b></summary>

Peça a um administrador para definir uma senha provisória em **Usuários**; no próximo acesso você cria uma nova.
</details>

---

<div align="center">
<sub>Cia do Médico · Sua saúde em nossa companhia</sub>
</div>
