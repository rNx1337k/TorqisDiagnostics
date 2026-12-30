<p align="center">
  <img src="imagens/banner.png" alt="Torqis" width="100%">
</p>

<p align="center">
  <b>Português</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/rNx1337k/TorqisDiagnostics/releases/latest"><img src="https://img.shields.io/github/v/release/rNx1337k/TorqisDiagnostics?label=vers%C3%A3o&color=3D7BFF&style=flat-square" alt="Versão"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1526?style=flat-square&logo=windows" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/estado-beta-E8343A?style=flat-square" alt="Estado: beta">
  <a href="https://www.instagram.com/torqis.pt/"><img src="https://img.shields.io/badge/Instagram-@torqis.pt-E4405F?style=flat-square&logo=instagram&logoColor=white" alt="Instagram @torqis.pt"></a>
</p>

<p align="center">
  <b>Programa de diagnóstico para oficinas do grupo VAG</b> — Volkswagen, Audi, Seat e Škoda.<br>
  Lê e apaga avarias, mostra valores em tempo real, codifica e adapta controladores e faz o relatório para o
  cliente.
</p>

<p align="center">
  <a href="https://github.com/rNx1337k/TorqisDiagnostics/releases/latest"><img src="https://img.shields.io/badge/Descarregar_para_Windows-2F5BFF?style=for-the-badge&logo=windows&logoColor=white" alt="Descarregar para Windows"></a>
</p>

<p align="center">
  <img src="imagens/02_autoscan.png" alt="Auto-Scan do Torqis" width="90%">
</p>

---

## Instalar

1. Abra a página da [última versão](https://github.com/rNx1337k/TorqisDiagnostics/releases/latest) e, em
   **Assets**, descarregue o **`Setup_Torqis_<versão>.exe`**.
2. Abra o ficheiro e siga o instalador. Ficam atalhos no menu Iniciar e no ambiente de trabalho.

> [!NOTE]
> Na primeira vez o Windows pode mostrar *"O Windows protegeu o PC"*: carregue em **Mais informações → Executar
> mesmo assim**.

Prefere não instalar? Descarregue o **`Torqis_<versão>_portatil.zip`**, extraia para qualquer pasta (até uma pen)
e abra o `Torqis.exe`. Os ficheiros `.sig` são as assinaturas que o programa usa para confirmar as actualizações:
não precisa deles.

Depois de instalado, o Torqis **actualiza-se sozinho**: só são instaladas versões assinadas pelo editor.

## Primeiros passos

1. Ligue o cabo ao PC e à tomada OBD do carro e ligue a ignição.
2. Em **Opções → Cabo**, carregue em **Detectar cabo**. O Torqis encontra a porta e o tipo de cabo.
3. Escreva a matrícula no **Início** (fica no histórico do carro) e faça um **Auto-Scan**.
4. Abra o controlador com avarias para ver o diagnóstico, os valores de medição e as funções de oficina.

Sem carro por perto? Em **Início → Experimentar sem carro** abre o simulador, com dados fictícios sempre
identificados como tal.

## O que faz

- **Auto-Scan** — lê todos os controladores e mostra as avarias de cada um, com a mais grave em destaque
- **Assistente de diagnóstico** — gravidade, causas prováveis e o que verificar em cada avaria
- **Valores em tempo real** em mostradores e gráficos, com testes guiados para motores TDI
- **Funções de oficina** — ajustes básicos, adaptação, codificação, login, teste de saídas e reposição do indicador
  de revisão. Cada valor gravado é lido de volta e o original fica guardado para repor
- **OBD-II / EOBD de qualquer marca** — avarias, prontidão para a inspecção e valores do motor
- **Relatórios para o cliente** com o logótipo da oficina, em PDF ou impressos
- **Histórico de diagnósticos e de clientes**, pesquisável por matrícula, VIN ou cliente
- **Simulador incluído** para experimentar tudo sem carro
- Em **português** e **inglês**

| | |
|---|---|
| <img src="imagens/01_home.png" alt="Início"> | <img src="imagens/03_faults.png" alt="Avarias e assistente de diagnóstico"> |
| <img src="imagens/04_live_data.png" alt="Valores em tempo real"> | <img src="imagens/05_obd.png" alt="OBD-II de qualquer marca"> |

## Que carros

| Carro | O que o Torqis faz |
|---|---|
| **VW, Audi, Seat e Škoda até cerca de 2005** — ex.: Golf IV, Passat B5, Audi A3 8L, Leon 1M, Octavia I | Diagnóstico completo, com codificação e adaptação |
| **VW, Audi, Seat e Škoda de cerca de 2004 a 2012** — ex.: Golf V e VI, Audi A3 8P, Passat B6, Octavia II | Avarias e valores de todos os controladores; codificação e adaptação nos que o Torqis reconhece |
| **VW, Audi, Seat e Škoda de cerca de 2013 em diante** | Só motor e caixa, por OBD-II. Os outros controladores ainda não são suportados |
| **Qualquer marca** (gasolina desde 2001, diesel desde 2004) | Avarias, prontidão para a inspecção e valores do motor, por OBD-II |

## O que precisa

- Um PC com **Windows 10 ou Windows 11 (64 bits)**
- Um cabo de diagnóstico:

| Cabo | Para |
|---|---|
| **Cabo KKL 409.1 com chip FTDI** (USB) | VW, Audi, Seat e Škoda até cerca de 2005 (linha K) |
| **OBDLink EX** (USB) | Grupo VAG com CAN, de cerca de 2004 a 2012, e OBD-II de qualquer marca |
| **Interface J2534** (ex.: Scanmatik 2 PRO) | Grupo VAG até cerca de 2012 (KWP2000 e CAN) e OBD-II. Os controladores mais antigos (KW1281) precisam do cabo KKL |
| **Adaptador ELM327** (USB ou Bluetooth) | Só OBD-II: avarias e valores do motor de qualquer marca |

Os cabos fechados de outros programas (por exemplo os HEX do VCDS, Autocom, Delphi) não funcionam: o Torqis
reconhece-os e explica porquê. Não sabe que cabo serve para o seu carro? Envie a marca, o modelo e o ano pelo
[Instagram](https://www.instagram.com/torqis.pt/).

## Licença

Os primeiros **14 dias** são um teste com tudo desbloqueado. Depois, sem licença, o programa passa a **modo
demonstração**: liga ao carro, identifica os controladores e diz que módulos têm avarias, mas mostra só parte das
avarias e dos valores e não altera nada no carro. A leitura OBD-II e o simulador continuam sem limites.

Para obter a licença: abra **Opções → Licença**, copie o **ID deste PC** e envie-o por mensagem no
[Instagram @torqis.pt](https://www.instagram.com/torqis.pt/). Cole a chave que receber e carregue em
**Activar licença**. A activação não precisa de internet.

## Perguntas frequentes

<details>
<summary><b>Precisa de internet?</b></summary>

Não. O diagnóstico e a activação da licença funcionam sem internet. Com internet, o programa procura versões novas
ao arrancar.
</details>

<details>
<summary><b>Onde ficam os dados dos clientes?</b></summary>

No próprio PC. O histórico, os relatórios e os dados dos clientes não são enviados para lado nenhum.
</details>

<details>
<summary><b>Funciona com carros de outras marcas?</b></summary>

Com um adaptador ELM327, lê as avarias e os valores do motor de qualquer marca por OBD-II. As funções completas
(todos os controladores, codificação, adaptação) são para Volkswagen, Audi, Seat e Škoda.
</details>

<details>
<summary><b>O Windows ou o antivírus avisam ao abrir. É seguro?</b></summary>

O aviso aparece porque o programa é novo e ainda não tem assinatura de código reconhecida pelo Windows. Descarregue
sempre desta página: as actualizações automáticas só instalam versões assinadas pelo editor.
</details>

<details>
<summary><b>O cabo não é encontrado.</b></summary>

Em **Opções → Cabo**, carregue em **Detectar cabo** com o cabo ligado e a ignição ligada. Se usar um adaptador
Bluetooth, emparelhe-o primeiro nas definições do Windows (o código costuma ser 1234 ou 0000). Em **Testar ligação ao
carro** o Torqis mostra passo a passo até onde a ligação chega.
</details>

## Estado

O Torqis está em **beta**. Todas as funções estão testadas com o simulador incluído, e a leitura de avarias foi
conferida com dados reais de um Audi A3 8L. **Falta ainda a confirmação em carros reais**: antes de comprar um cabo ou
uma licença, fale connosco. Os resultados simulados aparecem sempre identificados como tal.

## Contacto

Dúvidas, licenças, ou uma oficina que queira experimentar o Torqis em carros reais:
**[Instagram @torqis.pt](https://www.instagram.com/torqis.pt/)**.

---

<sub>Copyright © 2026. Todos os direitos reservados. Software proprietário: não pode ser copiado, modificado nem
redistribuído sem autorização escrita. VW, Audi, Seat e Škoda são marcas dos respectivos donos; o Torqis é um
produto independente, sem ligação à Volkswagen AG.</sub>
