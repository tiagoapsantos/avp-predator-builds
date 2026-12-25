# Predator: The Next Hunt (AvP Boomer Shooter)

**Predator: The Next Hunt** é um *boomer shooter* em primeira pessoa construído sobre **GZDoom 4.14.2**, onde entras na pele de um Yautja (Predador) a caçar Xenomorphs em instalações industriais, orbitais e colmeias Weyland-Yutani.

> **Download da versão mais recente:** [Releases](https://github.com/tiagoapsantos/avp-predator-builds/releases/latest)
>
> Build portátil *standalone* para Windows: basta descompactar o `.zip` e executar **`AvP_Predator.exe`** (não requer instalação prévia do GZDoom nem WADs externos).

---

## Filosofia do Projeto
O objetivo é cruzar a velocidade e leitura imediata de um *boomer shooter* clássico com a atmosfera pesada e tática dos jogos *Aliens vs. Predator* (1999–2010):
- **Exploração sem spoilers:** mapas multi-piso com atalhos de retorno estilo *Metroidvania*, segredos escondidos fora do caminho óbvio e portas trancadas sem indicadores intrusivos.
- **Combate ágil e tático:** cada arma e habilidade tem um papel claro — gerir energia entre *Cloaking*, *Thermal Vision*, *Plasma Caster* e *Netgun*, e recuperar vida/energia em execuções corpo-a-corpo com as *Wristblades*.
- **100% conteúdo próprio:** sem placeholders stock — texturas PBR, áudio sintetizado, menus, HUD e inimigos feitos especificamente para o projeto.

---

## Conteúdo Atual (v0.3.0-beta)
- **3 Níveis de Campanha + Arena de Testes:**
  - `IND01` — *Industrial Sector 01*: 9 zonas interligadas, cisternas inundadas, ala criogénica, escavação Derelict e Catedral do Ninho Real (5 segredos).
  - `IND02` — *Orbital Research Deck 02*: Ala Nostromo, Ponte Panorâmica Espacial, Hub Central da Fundição Orbital (inspiração *DOOM 2016*) e Núcleo do Reator (5 segredos).
  - `IND03` — *Sub-Deck 03: Deep Operations*: 10 zonas em escala expandida (~2.1× `IND02`), túneis arredondados estilo *Aliens*, esgotos subterrâneos, bloco de detenção, reator e Catedral Real da Colmeia (6 segredos).
  - `GYM01` — Arena de testes rápida.
- **Inimigos Xenomorph (rotações 5-way em todos os estados):** `Runner`, `Spitter`, `Facehugger` (salto à biomáscara), `Praetorian`, `Alpha Praetorian` e Ovos animados.
- **6 Armas do Predador:**
  1. **Wristblades** — melee rápido; kills restauram `+15` Energia e `+8 HP`.
  2. **Combi-Stick** — lança telescópica com ataque rápido e arremesso.
  3. **Smart Disc** — disco cortante guiado.
  4. **Flechette Shredder** — rajada cinética de alta cadência (0 energia).
  5. **Plasma Caster** — bolt com lock-on suave (`LMB`, 18E) e Overcharge com splash (`RMB`, 35E).
  6. **Netgun** — imobiliza Xenomorphs (`3.5s` / Praetorian `1.75s`) com `+35%` dano melee (15E).
- **5 Níveis de Dificuldade:** *Easy* (por defeito), *Normal*, *Hard*, *Very Hard* e *Nightmare* (`FastMonsters`).

---

## Features Gráficas
- **Pipeline PBR completo:** mais de 225 sets de texturas com mapas Normal (`_N`), Metallic (`_M`), Roughness (`_R`), Ambient Occlusion (`_AO`) e Brightmap (`_BM`).
- **Iluminação dinâmica e sombras:** *shadowmaps* de luzes dinâmicas (`gl_light_shadowmap`), *bloom*, SSAO, lanterna tática com foco dinâmico + *bounce* suave e bateria dedicada, e brilho dinâmico por arma equipada e disparo.
- **Água e vidro realistas:** água subterrânea com ondulação em tempo real (`ANIMDEFS`) e reflexo planar (`floor_reflect`), e vidro PBR reflexivo (`L2GLASS`) em cápsulas crio e pontes espaciais.
- **Suporte nativo 16:9 e 21:9 Ultrawide:** sprites de armas calibrados ponta-a-ponta sem cortes nem margens laterais.
- **Automap tático de alto contraste:** fundo preto, arquitetura branca, portas/segredos a amarelo, portas trancadas e inimigos a vermelho, e itens a azul.

---

## Técnicas Utilizadas
- **Engine & Scripting:** GZDoom 4.14.2 em **ZScript** (movimento com Double Jump e Dash com *i-frames*, visão térmica, camuflagem, lanterna com bloqueio dedicado via `InputProcess`, HUD tático, menu interativo e IA de inimigos).
- **Mapas UDMF gerados por script:** construção programática de geometria UDMF (`maps/IND01..03.wad`) com validação de arestas, pisos 3D, túneis chanfrados (`Plane_Align 181`), iluminação setorial e spawns.
- **Modelos 3D PBR reais (`.obj` + `MODELDEF`):** props 3D com *vertex normals* e `SurfaceSkin` PBR (cápsulas de hibernação, geradores, consolas, válvulas, talhas, terminais) combinados com `+WALLSPRITE` para vítimas encasuladas nas paredes das zonas infestadas e decals 3D de ácido.
- **Áudio custom:** 46 efeitos sonoros sintetizados por pipeline dedicado (`SNDINFO`) e banda sonora dedicada.

---

## Controlos — Teclado & Rato
| Ação | Tecla / Botão |
| :--- | :--- |
| Mover | `W` `A` `S` `D` |
| Olhar / Apontar | Rato |
| Ataque Primário | `Botão Esquerdo (LMB)` |
| Ataque Secundário / Alt-Fire | `Botão Direito (RMB)` |
| Saltar / Double Jump | `Espaço` |
| Interagir / Portas / Painéis | `E` (ou `Use`) |
| **Directional Dash** (*i-frames*) | `Shift` |
| **Cloaking** (Camuflagem) | `C` |
| **Thermal Vision** (Visão Térmica) | `V` |
| **Lanterna Tática** (bateria dedicada) | `X` |
| **Arrancar Facehugger** | `F` (ou Attack/Jump) |
| Selecionar Arma | `1` a `6` ou Roda do Rato |
| Mapa (Automap) | `Tab` |
| Menu / Pausa | `Esc` |

---

## Controlos — Comando (Xbox XInput & PS4 DualShock 4)
Suporte nativo ativo por defeito para **Xbox (XInput)** e **PS4 DualShock 4 (DirectInput / Steam / DS4Windows)**.

| Ação | Xbox (XInput) | PS4 (DualShock 4) |
| :--- | :--- | :--- |
| Ataque Primário | `RT` | `R2` |
| Ataque Secundário / Alt-Fire | `LT` | `L2` |
| Saltar / Double Jump | `A` | `Cruz (×)` |
| Directional Dash | `B` ou `L3` | `Círculo (○)` ou `L3` |
| Interagir / Portas / Painéis | `X` | `Quadrado (□)` |
| Arma Anterior / Seguinte | `LB` / `RB` (ou `D-Pad ◄/►`, `Y`) | `L1` / `R1` (ou `D-Pad ◄/►`, `△`) |
| Visão Térmica | `D-Pad ▲` | `D-Pad ▲` |
| Cloaking (Camuflagem) | `D-Pad ▼` | `D-Pad ▼` |
| Agachar (Crouch) | `R3` | `R3` |
| Automap | `Back / View` | `Share` |
| Menu / Pausa | `Start / Menu` | `Options` |

> Podes reconfigurar qualquer tecla ou botão no menu `OPTIONS` → `Customize Controls` → **Predator Controls**.