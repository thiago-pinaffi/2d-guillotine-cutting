# Plano de Corte — Otimizador de corte 2D

Um programa que calcula **como cortar chapas** (de MDF, madeira, vidro, etc.)
aproveitando o máximo do material e **desperdiçando o mínimo**. Você informa o
tamanho da chapa e a lista de peças que precisa; o programa organiza os cortes
e desenha o plano de cada chapa.

Feito para ser usado por qualquer pessoa, sem conhecimento técnico. Roda no seu
próprio computador — **nenhum dado é enviado para a internet**.

> Peças de cores (ou materiais) diferentes são cortadas em chapas separadas,
> como acontece de verdade na produção.

---

## O que ele faz

- Calcula o corte de várias peças em chapas, minimizando o número de chapas.
- Aceita a lista de peças **digitada na tela** ou **importada de uma planilha**
  Excel (útil quando são muitas peças).
- Desenha cada chapa **em escala**, com as peças coloridas.
- Permite **baixar** o plano de corte (para imprimir) e uma planilha com os
  resultados.
- Respeita a regra real de produção: **cada cor/material vai em chapas próprias**.

---

## Como instalar (Windows) — passo a passo

Você só faz isto **uma vez**.

1. Nesta página do GitHub, clique no botão verde **`Code`** e depois em
   **`Download ZIP`**.
2. Encontre o arquivo `.zip` baixado (normalmente na pasta **Downloads**),
   clique com o botão direito e escolha **`Extrair tudo…`**. Escolha um lugar
   fácil, como a **Área de Trabalho**.

   > **Importante:** extraia o ZIP antes de usar. Não tente rodar os arquivos
   > de dentro do ZIP sem extrair.

3. Abra a pasta extraída e dê **dois cliques** em **`INSTALAR.cmd`**.
   - Se o Windows mostrar um aviso azul ("O Windows protegeu seu computador"),
     clique em **`Mais informações`** e depois em **`Executar assim mesmo`**.
     Isso acontece porque o programa é gratuito e não tem certificado pago; é
     seguro.
   - O instalador vai verificar se o **Python** já existe no seu computador.
     Se não existir, ele **baixa e instala sozinho** (precisa de internet nessa
     hora). Depois prepara tudo o que o programa precisa.
   - Aguarde a mensagem **"INSTALAÇÃO CONCLUÍDA COM SUCESSO"**.

4. Pronto. O instalador cria um atalho **`Plano de Corte`** na sua Área de
   Trabalho.

## Como usar (todo dia)

- Dê **dois cliques** no atalho **`Plano de Corte`** na Área de Trabalho
  (ou no arquivo **`Iniciar Plano de Corte.cmd`** dentro da pasta).
- Uma janela preta abre e, em seguida, o programa aparece **no seu navegador**.
- **Deixe a janela preta aberta** enquanto usa o programa. Para fechar o
  programa, feche essa janela.

### Dentro do programa

1. **A chapa** — informe a largura e a altura da sua chapa.
2. **As peças** — de dois jeitos:
   - Digite cada peça (largura, altura, cor, quantidade); ou
   - Clique em **Baixar planilha-modelo**, preencha no Excel, salve, e
     **arraste o arquivo** para a área de importação. A tabela é preenchida
     sozinha — e você ainda pode editar à mão.
   - Use a **mesma unidade** (por exemplo, milímetros) para a chapa e as peças.
3. **Parâmetros do algoritmo** *(opcional)* — clique para expandir e ajustar.
   Passe o mouse no **`i`** de cada item para entender. Em dúvida, deixe como
   está.
4. Clique em **Calcular plano de corte**. O desenho de cada chapa aparece.
5. **Baixe** o resultado: o **plano de corte** (para ver/imprimir) ou a
   **planilha de resultados**.

---

## Perguntas comuns

**Preciso instalar o Python antes?**
Não. O instalador cuida disso: se já houver um Python adequado, ele reaproveita;
se não, instala automaticamente.

**Funciona sem internet?**
O programa em si funciona sem internet. A internet só é necessária **durante a
instalação**, e apenas se algo precisar ser baixado.

**Meus dados vão para algum servidor?**
Não. Tudo roda no seu computador. A janela do navegador é apenas a tela do
programa, servida localmente (`localhost`).

**O antivírus reclamou. É perigoso?**
Não. Programas gratuitos sem certificado pago costumam gerar esse aviso. O
código-fonte está todo aqui, aberto para inspeção.

**Como desinstalo?**
Basta apagar a pasta extraída e o atalho da Área de Trabalho. O programa não
espalha arquivos pelo sistema (fica tudo dentro da pasta, num ambiente isolado).

---

## Para quem é técnico

O programa resolve o **problema de corte guilhotinado bidimensional em três
estágios** (2D three-stage guillotine cutting stock problem) com um **algoritmo
genético populacional**. A restrição de cor é tratada por agrupamento: cada cor
é resolvida de forma independente e o total de chapas é somado.

Arquitetura, em resumo:

- `src/empacotador/` — o *decoder*: transforma um cromossomo (ordem de peças)
  numa solução física (hierarquia Chapa → Faixa → Sub-faixa → Peça).
- `src/algoritmo_genetico/` — o algoritmo genético: população, seleção,
  cruzamento por elitismo, mutação, *destroy-and-repair*, injeção de
  diversidade e *restart* parcial.
- `src/solver_api.py` — camada de aplicação (restrição de cor, validação, saída
  em JSON).
- `webapp/` — interface web local (Flask + HTML/CSS/JS).

### Rodar manualmente (desenvolvedores)

```bash
pip install -r requirements.txt
cd webapp
python app.py
# abre em http://localhost:5000
```

Requisitos: Python 3.10+ (as dependências estão em `requirements.txt`).

---

## Créditos e termos de uso

Este software é fruto da **dissertação de mestrado de Thiago da Silva Pinaffi**
(thiagospinaffi@gmail.com). Foi baseado em uma **indústria brasileira de móveis
de pequeno porte**, fabricante de mesas, cadeiras e beliches.

**É proibida a comercialização.** O software é livre para uso em pequenas
empresas. Consulte o arquivo [`LICENSE`](LICENSE) para os termos completos.

Para mais informações, entre em contato pelo e-mail acima.
