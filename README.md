# TI-Nspire – Script NBR 6118 (Aço Mínimo)

Este repositório contém um aplicativo em **Lua para TI-Nspire** que calcula o **aço mínimo** conforme a **NBR 6118** para VIGA, LAJE e PILAR.

## Estrutura do repositório

```
├── src/
│   └── AsMin_VigaLajePilar_NS_SHORT.lua   # Script Lua completo
├── examples/
│   ├── TI-Nspire_Folha_Modelo.pdf         # Guia rápido com variáveis
│   ├── TI-Nspire_Folha_Modelo.csv         # Lista de variáveis (sem valores)
│   ├── TI-Nspire_Exemplo_Inicial.csv      # Exemplo inicial com valores
│   └── TI-Nspire_Exemplo_Inicial.xlsx     # Exemplo inicial em planilha (3 abas)
└── README.md
```

## Como usar

1. **Carregar o script**  
   Abra o Editor de Script no TI-Nspire, copie o conteúdo de `src/AsMin_VigaLajePilar_NS_SHORT.lua`, clique em **Set Script** e rode no documento.

2. **Criar as entradas via Folha de Cálculo**  
   Em cada célula, digite o valor e use **menu → Variáveis → Guardar Var**.  
   Nomeie conforme indicado em `examples/TI-Nspire_Folha_Modelo.csv`.

3. **Rodar o app**  
   - Tecle **[V]** para viga, **[L]** para laje, **[P]** para pilar.  
   - Use **[1]/[2]** para trocar o layout e **↑/↓** para scroll.  
   - Atalhos: **[4][5][6][8][0][2]** escolhem bitolas (lajes).  
   - **[c]** limpa variáveis conhecidas, **[C]** limpa todas.

## Exemplo inicial

Veja `examples/TI-Nspire_Exemplo_Inicial.csv` e `.xlsx` com valores sugeridos.

## Licença

Uso livre para fins acadêmicos e profissionais.
