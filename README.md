# Plane Crazy Workbench

A browser-based toolkit for planning, measuring and building precise structures in **Plane Crazy (Roblox)**.

**[Open Workbench](https://workbench.wkcdev.dev/)** · [WKC.DEV](https://wkcdev.dev/) · [Português (Brasil)](#português-brasil)

![Version](https://img.shields.io/badge/version-4.2.0--beta.17-E53935)
![Platform](https://img.shields.io/badge/platform-Web-181818)
![Processing](https://img.shields.io/badge/processing-local-181818)
![Status](https://img.shields.io/badge/status-beta%20pre--release-929292)

> **Pre-release — 4.2.0-beta.17.** Check the version displayed in the hosted application. Back up important projects before updating.

## Overview

Plane Crazy Workbench helps builders convert real-world measurements into in-game dimensions, inspect 3D reference models and calculate the geometry required to build aircraft, vehicles and other structures.

The application is free to use, requires no account and processes construction data locally in the browser. It is designed primarily for desktop and laptop computers.

## Features

| Page | Description |
| --- | --- |
| Home | Quick start, navigation and recent projects. |
| Workspace | Import, orient, calibrate and measure 3D reference models. |
| Tools | Independent calculators and parametric construction tools. |
| Mechanisms | Reserved for future research and in-game physics validation. |
| Projects | Save, open and manage construction projects locally. |
| Settings | Language, appearance, scale, display preferences, privacy and storage management. |

In **Projects**, use **Save project** to add a project to the local library. For an open library project, **Update project** saves to the same card. The library sits below the editor and lets you download a project's saved JSON directly from its card.

To move your library to another browser or computer, choose **Download all as JSON**. Open that file with **Import library** on the destination device. Importing adds copies alongside existing projects.

### Workspace

- Import local GLB, glTF, OBJ and STL models, including drag and drop.
- WebGL 2 rendering with a software-rendered fallback.
- Orthographic views, orbit camera, pan, zoom and XYZ orientation indicator.
- Physical model rotation, axis mapping and uniform scale calibration.
- Adjustable grid, wireframe, textures, transparency and custom viewer background.
- Eyedropper for sampling a model's material or texture with copyable RGB and HEX codes.
- 3D ruler with vertex, edge and grid snapping.
- Independent component visibility and measurement inclusion.
- Cross-sections along X, longitudinal profiles and measurement history.
- Transfer measured section dimensions directly to Outlines and polygons.
- CSV/JSON measurement exports and SVG/PNG view blueprints.

### Tools

Tools can be used without importing a 3D model.

| Tool | Purpose |
| --- | --- |
| Scale converter | Bidirectional conversion between real-world units, blocks, studs and virtual meters. |
| Coordinate distance | Calculate straight-line distance and displacement between two 3D points. |
| Triangle calculator | Solve SSS, SAS, ASA and right triangles. Lay out the diagonal as a staircase of wedges up to one block wide and one block high. |
| Outlines and polygons | Set the width and height of a section or the diameter of a regular polygon with 3–128 faces. Inspect lengths, headings and turns in a shared diagram and face table. Regular polygons include geometric measurements for Angle Locks and the Compressor. |
| Slope calculator | Calculate the inclination and length of a segment. |
| Fuselage builder | Plan longitudinal stations and calculate panels connecting sections with matching face counts. |
| Wing builder | Define the planform by tip chord or by leading and trailing edge sweep, then set dihedral and twist. Define vertical thickness by chord percentage, root and tip dimensions, or independent upper and lower slopes. Inspect the stations, rotate the 3D model and export one wing or a mirrored pair as OBJ in blocks. |
| Air intakes and transitions | Define an inner opening and outer contour at both ends of a transition. Adjust the length, inner offsets and the rotation of each end, compare opening and ring areas, and inspect both walls in 3D. Air intake mode provides a single-section view. Both modes show the distance from each contour center to the midpoint of the selected edge and offer a block grid and CSV and SVG exports. |
| Calculation history | Save calculator and construction results locally, search by name or value, filter by tool, and copy dated records. Construction records include a summary and table rows. Export CSV for full tables when a record reaches its size limit. |

Interactive 3D previews in the fuselage and engine/nozzle/transition tools support rotation, pan, zoom, orthographic views and a synchronized XYZ orientation indicator. Start sections are red, end sections are blue and connecting edges are gray. The selected-panel inspector uses the same color convention and a fitted geometric diagram; non-planar panels are projections, not exact flat templates.

Geometry parameters use an explicit **Apply** action, preserving the last valid result while inputs are being edited. **Discard changes** restores the last applied values.

### 3D navigation

The Workspace and interactive construction previews share a front three-quarter starting orientation, with positive X pointing to the right, positive Y to the left and positive Z upward. This assumes that the imported reference model is correctly oriented (front at minimum X). Use the model orientation controls if necessary. Saved projects may restore their own camera position.

| Control | Action |
| --- | --- |
| Left mouse drag | Orbit the model |
| Right/middle mouse drag or Shift + drag | Pan |
| Mouse wheel | Zoom. Set the sensitivity in the 3D controls or display preferences. |
| 3D, Front, Rear, Side, Top, Bottom | Select a view while retaining zoom |
| Fit | Reset the zoom and frame the current view |

The orientation indicator rotates with the camera: X (red), Y (green), Z (blue). Section colors identify the longitudinal start/end, not the coordinate axes. Camera controls do not modify construction dimensions.

## Getting started

### Online

Open [workbench.wkcdev.dev](https://workbench.wkcdev.dev/) in a modern browser. No account or installation is required.

### Offline

1. Use **Download offline version** in the application, or get the standalone HTML from [GitHub Releases](https://github.com/Wilson-Cecchi/Plane-Crazy-Workbench/releases).
2. Save the HTML file on your computer.
3. Open it in your browser.

The distributed application is contained in a single HTML file, with no mandatory external libraries, package installation or backend for calculations. Browser restrictions may affect persistent storage, clipboard access or other APIs when opened through `file://`.

### Local development

With the application HTML saved as `index.html` in the repository root:

```bash
git clone https://github.com/Wilson-Cecchi/Plane-Crazy-Workbench.git
cd Plane-Crazy-Workbench
python3 -m http.server 8000
```

Open <http://localhost:8000/>. Python is only used here to serve the static file; it is not an application dependency. If testing a newer beta that has not yet been committed, place that HTML in the repository as `index.html` first.

### Basic workflow

1. Open **Workspace** and import a reference model you have permission to use.
2. Correct its orientation and select a known real-world dimension to calibrate the scale.
3. Inspect the model, measure distances or select a cross-section.
4. Send the measured dimensions to **Tools**, or enter dimensions manually.
5. Set the desired face count and other parameters, then select **Apply**.
6. Inspect the calculated parts, export measurements or save the project as JSON.

For glTF models with separate resources, select the `.gltf`, `.bin` and texture files together. For OBJ, include the `.mtl` and associated textures when available. GLB is generally the simplest choice when its resources are embedded.

## Coordinate system and scale

| Axis | Meaning |
| --- | --- |
| X | Longitudinal / length |
| Y | Lateral / width |
| Z | Vertical / height |

The origin of an oriented reference mesh is normalized to minimum X, centered Y and minimum Z. Geometry and construction measurements are primarily expressed in blocks; angles are in degrees and areas in square blocks.

| Scale preset | Real meters per block |
| --- | ---: |
| Roblox / Plane Crazy reference | 0.70 |
| WKC Custom | 0.75 |
| Metric | 1.00 |
| Custom | User-defined |

The initial reference combines Roblox's documented conversion of **1 stud = 0.28 m** with an adjustable community estimate of **2.5 studs per Plane Crazy block**. The latter has not been officially or experimentally verified by this project.

```text
blocks = real_meters / real_meters_per_block
studs = blocks × studs_per_block
virtual_meters = studs × 0.28
```

The real-world representation scale is separate from the virtual stud conversion. Existing projects retain their saved scale. Decimal input accepts both commas and periods.

Reference: [Roblox Creator Documentation — Units](https://create.roblox.com/docs/physics/units).

## Privacy, security and storage

The Workbench is a local-processing application. Its HTML does not intentionally upload imported models, textures, measurements, projects or preferences, and does not include its own analytics or telemetry. Online access still exposes normal HTTP request metadata to the hosting infrastructure. Downloading the offline HTML requests the application file from the same origin when online.

| Storage | Contents |
| --- | --- |
| RAM / GPU memory | Current models, textures and calculations. |
| LocalStorage | Preferences, UI state and measurement/calculation histories. |
| IndexedDB | Saved projects, library metadata and optional session recovery. |
| Local files | Exported projects, settings, CSV data, blueprints and offline HTML. |

Settings include storage estimates, history retention (7, 30 or 90 days), a temporary session mode, history/recovery cleanup and deletion of application-managed local data. The default history retention is 30 days; manually saved projects do not expire automatically. Exported files are not deleted by these controls.

Local data is **not encrypted by the Workbench**. Browser profiles, private browsing, storage quotas and eviction policies affect persistence. Deleting data in the application is not forensic erasure. Use **Export JSON** to keep a backup outside browser storage. If site data is cleared, **Import JSON** can restore the saved project on this device or another one.

Input protections include file-size limits, structural and geometric validation, texture checks, project validation, worker-based model parsing with cancellation, CSV formula-injection mitigations and a restrictive Content Security Policy (CSP). These measures are not a guarantee of security; the beta has not completed exhaustive security testing.

### Import and storage limits

| Resource | Current limit |
| --- | ---: |
| Individual 3D import file | 100 MiB |
| Combined import files | 200 MiB |
| JSON project | 256 MiB |
| Triangles | 1,000,000 |
| Vertices | 3,000,000 |
| Mesh groups | 512 |
| Geometry data | 128 MiB |
| Individual texture | 4096 × 4096 pixels |
| Local project library | 250 MiB (estimated) |

Aggregate texture limits and browser memory restrictions also apply. These limits are protective caps, not guaranteed performance targets.

## Compatibility and known limitations

- A modern desktop browser with JavaScript enabled is recommended. Hardware-accelerated WebGL 2 is preferable for larger models.
- GLB/glTF materials are simplified; Draco, Meshopt and KTX2 compressed resources are not supported. OBJ/MTL support is basic; STL is geometry-only.
- Imported measurements depend on model fidelity, orientation and calibration. Cross-section bounds include all components enabled for measurement.
- Fuselage and transition calculations currently connect sections with matching face counts. Non-planar panels may require triangulation.
- Wing geometry is theoretical and does not generate a full airfoil. Air intake dividers are visual references; the intake tool does not yet generate a complete longitudinal 3D duct.
- Angle Locks and Compressor results are ideal geometry, not experimentally validated in-game part settings. No aerodynamic, engine or mechanism physics simulation is provided.
- Full cross-browser, offline, GPU, IndexedDB, large-model and security stress testing is still pending.
- Direct URL imports are not implemented in this release.

## Development and versioning

The current standalone build uses HTML5, CSS, JavaScript, WebGL 2/GLSL, Canvas 2D, SVG, Web Workers, typed arrays and browser storage APIs. There is no mandatory server-side calculation service.

The project follows [Semantic Versioning 2.0.0](https://semver.org/):

- `MAJOR`: incompatible changes to the documented public contract.
- `MINOR`: backward-compatible functionality.
- `PATCH`: backward-compatible bug fixes.
- `-beta.N` and `-rc.N`: pre-release builds.

Project JSON schema versions are independent of application release numbers. The current project format is V4.

**Important for contributors:** whenever the inline JavaScript changes, regenerate its SHA-256 CSP hash and verify that the browser executes the script with CSP enabled. Do not relax the policy to bypass a stale hash. Preserve local processing, offline distribution, bilingual UI and compatibility with saved projects.

## Roadmap

- Complete browser, GPU, offline, storage and security regression testing.
- Benchmark large models and measure resource usage.
- Expand construction geometry, blueprints and documentation.
- Modularize development sources while retaining a standalone HTML distribution.
- Research and validate advanced mechanisms in the game before implementing them.
- Evaluate a native desktop edition only after the web application is mature and user feedback supports the decision.

## Feedback and contributions

Use [GitHub Issues](https://github.com/Wilson-Cecchi/Plane-Crazy-Workbench/issues) to report bugs or suggest features. Include the application version, browser and operating system, steps to reproduce, expected behavior and actual behavior. Share screenshots or minimal test models only if you have permission to disclose them.

For security-sensitive issues, avoid posting exploit details or private project files publicly. Use a private reporting channel when available.

## Credits and licensing

Developed by **[WKC.DEV](https://wkcdev.dev/)** (Wilson Cecchi).

- Roblox Creator Documentation — unit reference.
- `namnam` — preliminary reference to an edge matching angle/compressor calculator; original attribution and link still require confirmation.

This is an independent community tool and is not officially affiliated with Roblox Corporation or the developers of Plane Crazy.

Only import models you have permission to use. Model assets retain their respective licenses. The project license is not asserted by this README; consult the repository's license, if present. Free access does not itself grant redistribution or modification rights.

---

## Português (Brasil)

O **Plane Crazy Workbench** é uma ferramenta Web para medir modelos 3D, converter escalas e planejar construções no Plane Crazy (Roblox). A aplicação é gratuita, não exige conta e processa os dados de construção localmente no navegador.

**Acesse:** [workbench.wkcdev.dev](https://workbench.wkcdev.dev/) · **Versão documentada:** `4.2.0-beta.17` (pré-lançamento).

### Áreas da aplicação

| Página | Finalidade |
| --- | --- |
| Início | Guia rápido e acesso às ferramentas. |
| Área de trabalho | Importação GLB/glTF/OBJ/STL, orientação, calibração, régua 3D, cortes e perfil longitudinal. |
| Ferramentas | Conversão de escala, distâncias, triângulos, contornos e polígonos, fuselagens, asas, entradas de ar e transições. |
| Mecanismos | Em desenvolvimento; depende de pesquisa e testes de física dentro do jogo. |
| Projetos | Exportação e importação JSON, biblioteca local e recuperação opcional. |
| Configurações | Idioma, tema, unidades, escala, precisão, privacidade e armazenamento. |

Em **Projetos**, use **Salvar projeto** para adicionar à biblioteca local. Ao abrir um projeto da biblioteca, **Atualizar projeto** grava no mesmo card. A biblioteca fica abaixo do editor e permite baixar o JSON salvo de cada projeto pelo próprio card.

Para levar a biblioteca a outro navegador ou computador, use **Baixar todos em JSON**. No destino, selecione esse arquivo em **Importar biblioteca**. A importação adiciona cópias aos projetos que já estão na biblioteca.

Em **Triângulos**, a opção **Divisão em degraus** mostra como montar a diagonal de um triângulo retângulo com cunhas de até 1 bloco de largura e de altura. A tabela indica a posição e as medidas de cada cunha.

Na **Área de trabalho**, ative o **Conta-gotas** e selecione um ponto do modelo para ver a cor do material ou da textura. Clique no código RGB ou HEX para copiar.

Em **Entradas de ar e transições**, selecione uma face para ver o raio em blocos, do centro de cada contorno até o meio da face. A abertura interna usa seu próprio centro quando está deslocada.

### Como utilizar

1. Abra o site ou baixe o HTML pelo botão de versão offline e abra-o no navegador.
2. Na Área de trabalho, importe um modelo e calibre uma dimensão conhecida. Se não precisar de um modelo, acesse Ferramentas diretamente.
3. Faça medições ou envie as dimensões de um corte para a calculadora manual.
4. Edite os parâmetros e clique em **Aplicar** para atualizar o resultado. **Descartar alterações** restaura os últimos valores aplicados. As visualizações 3D permitem girar, mover e aproximar a geometria.
5. Exporte suas medidas, blueprints ou o projeto JSON.

A aplicação foi projetada para desktops e notebooks. Não é necessário instalar o Python, Node.js ou qualquer outra dependência para utilizá-la. O servidor local descrito na seção de desenvolvimento é opcional.

### Navegação 3D

A Área de trabalho e as prévias interativas de fuselagem, motores, bocais e transições iniciam em uma vista frontal de três quartos, com X positivo para a direita, Y positivo para a esquerda e Z positivo para cima. Essa orientação pressupõe que a frente do modelo esteja no X mínimo. Projetos salvos podem restaurar a própria câmera.

Arraste com o botão esquerdo para girar, com o botão direito ou central (ou Shift + arraste) para mover e use a roda do mouse para aproximar. As vistas predefinidas preservam o zoom; **Enquadrar** restaura o enquadramento da vista selecionada. O indicador XYZ acompanha a câmera. Nas construções, vermelho identifica a seção inicial, azul a final e cinza as arestas de transição. As cores também identificam os lados nos esquemas dos painéis correspondentes. Painéis não coplanares são representados por projeções, não por moldes planos exatos.

### Escalas e precisão

O preset inicial utiliza 0,70 m reais por bloco, a partir de 0,28 m por stud e da referência comunitária ajustável de 2,5 studs por bloco. Essa última equivalência ainda precisa de validação. Também estão disponíveis os presets WKC (0,75 m), métrico (1 m) e personalizado. X representa comprimento, Y largura e Z altura. Os resultados geométricos não são garantias de comportamento físico no Plane Crazy.

### Privacidade e segurança

Modelos e cálculos são processados no dispositivo. Preferências e históricos utilizam LocalStorage; projetos e recuperação opcional utilizam IndexedDB. Não há telemetria própria no HTML, mas a hospedagem recebe os metadados HTTP normais. Os dados locais não são criptografados pela aplicação.

Em Configurações, é possível consultar estimativas de armazenamento, definir a retenção dos históricos, ativar uma sessão temporária e limpar dados locais. Projetos salvos manualmente não são removidos por antiguidade. Use **Exportar JSON** para guardar um backup fora do armazenamento do navegador. Se os dados do site forem apagados, use **Importar JSON** para restaurar o projeto neste ou em outro dispositivo.

### Estado do desenvolvimento

A beta contém validação de entradas e arquivos, limites de recursos, proteções de exportação e CSP restritiva. Ainda requer testes completos de segurança, desempenho, compatibilidade offline, WebGL 2 e persistência. As ferramentas de mecanismos e a versão desktop permanecem adiadas. As limitações detalhadas e os limites de importação estão documentados nas seções em inglês acima.

O projeto segue [SemVer 2.0.0](https://semver.org/lang/pt-BR/). Para sugestões ou erros, utilize as [Issues do GitHub](https://github.com/Wilson-Cecchi/Plane-Crazy-Workbench/issues).

Desenvolvido por **WKC.DEV**. Projeto independente, sem afiliação oficial com Roblox ou Plane Crazy.
