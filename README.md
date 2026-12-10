# Plane Crazy Workbench

Ferramenta web gratuita para medir modelos 3D e planejar construções no Plane Crazy, do Roblox. Use a malha como referência ou informe as dimensões diretamente nas calculadoras. A interface está disponível em português e inglês.

**Versão deste repositório:** `V4.2.0-beta.14`

[Abrir o Workbench](https://workbench.wkcdev.dev/)

## Primeiros passos

1. Abra a **Área de trabalho** e importe um modelo `.glb`, `.gltf`, `.obj` ou `.stl`. Se o modelo tiver arquivos auxiliares, como `.bin`, `.mtl` ou texturas, selecione-os junto com ele.
2. Oriente a malha e calibre a escala com uma dimensão conhecida. Use a **Régua 3D**, o **Corte transversal** ou o **Perfil longitudinal** para consultar dimensões em blocos.
3. Abra **Ferramentas** para calcular a geometria a partir das medidas. A **Seção transversal manual** também funciona sem um modelo. Nas calculadoras com o botão **Aplicar**, clique nele para atualizar os resultados e as exportações.
4. Em **Projetos**, salve um arquivo JSON para retomar o trabalho ou guarde o projeto na biblioteca local do navegador.

## Recursos

- Conversão entre blocos, studs e metros virtuais, cálculos de distância e triângulos, e ferramentas para ângulos e polígonos.
- Planejamento de seções, fuselagens, asas, entradas de ar e bocais com prévias interativas nas ferramentas de construção.
- Exportação de medidas e tabelas em CSV e de desenhos técnicos em SVG nas ferramentas compatíveis.
- Configurações de idioma, tema, escala, retenção de histórico e armazenamento local. A área **Mecanismos** está em desenvolvimento.

## Uso offline e desenvolvimento local

Selecione **Baixar versão offline** na barra superior do Workbench ou salve o arquivo [index.html](./index.html) deste repositório. Depois, abra o HTML no navegador. O visualizador 3D requer suporte a WebGL 2.

O aplicativo reúne HTML, CSS e JavaScript em um único arquivo. Para testar a partir de um clone, execute `python3 -m http.server 8000` na raiz do repositório e abra `http://localhost:8000`. A importação de modelos e os cálculos são processados no navegador.

## Créditos

Desenvolvido por Wilson Cecchi. A seção **Sobre e créditos** do Workbench registra a referência preliminar para os cálculos de Angle Locks e Compressor.

[WKC.DEV](https://wkcdev.dev/)
