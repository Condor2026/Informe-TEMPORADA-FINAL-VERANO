# INFORME DE INTELIGENCIA DE AMENAZAS CIBERNÉTICAS (CTI)
## La Gran Red Criminal: Análisis de Interconexiones, Capacidades y Planes — Cierre de Verano 2026

**Clasificación:** TLP:CLEAR  
**Autor:** @Panda_Sec_intel — GitHub: [Condor2026](https://github.com/Condor2026)  THREATINTEL
**Fecha:** 15 de septiembre de 2026  
**Fuentes primarias:** 27 dossiers públicos de Condor2026 (KillNet, NoName057(16), CIBERWAR, CTI GLOBAL, CTI RUSSIAN, Jabaroot, ShinyHunters, Dossier 764 & Gov.eth, serie Diabolic, Keltic Kraken, goo.su, entre otros), Sistema Andrómeda (9.283 eventos, feb–jul 2026).  
**Fuentes secundarias:** Check Point Research, Fortinet, Flashpoint, ESET, ExtraHop, CERT-EU, NCSC, CISA, Mjolnir Threat Analytics Center, Cyble, Mallory, Radware, WEF, CyberProof, NTT DATA, PwC, Panda Security.

---

# ÍNDICE

1. Resumen Ejecutivo: La Red, No Los Nodos
2. Metodología y Fuentes
3. Panorama Global de Amenazas 2026
4. Mapa Completo de Actores (27 Dossiers Cruzados)
5. La Gran Red: Análisis de Interconexiones
6. Hacktivismo Prorruso: Capacidades, Preparación y Planes
7. Nuevo Eje de Amenazas: Sudeste Asiático
8. Ciberdelincuencia Organizada: La Federación Criminal
9. Amenazas Híbridas y Crimen Organizado
10. Actores Estatales y APT
11. La Subestimación Sistémica: Un Error Gravísimo
12. Eventos Reportados: Cronología del Verano 2026
13. Análisis de Riesgos por Nivel
14. Evaluación de Riesgo por Sector
15. Indicadores de Compromiso (IOCs)
16. Herramientas y Capacidades del Ecosistema Condor2026
17. Recomendaciones Estratégicas
18. Tendencias Emergentes
19. Conclusiones
20. Anexos

---

# 1. RESUMEN EJECUTIVO: LA RED, NO LOS NODOS

El período estival de 2026 (junio–agosto) cierra con una **intensificación y fragmentación del ciberconflicto global sin precedentes**. Los datos agregados confirman un **incremento del 16% interanual en ciberataques semanales** a nivel global (2.336 por organización), con Latinoamérica a la cabeza (3.561 ataques semanales, +19%) y España registrando 2.068 en julio y 2.192 en agosto. El ransomware notificado en julio alcanzó **964 ataques (+87% interanual)**, mientras que el acumulado anual de víctimas asciende a 7.831 (+389% interanual). El sistema Andrómeda ha procesado **más de 9.283 eventos** procedentes de canales de Telegram prorrusos entre febrero y julio de 2026.

Pero las métricas agregadas no cuentan la historia completa. Lo que cuentan los 27 dossiers es otra cosa:

**1. Los hacktivistas prorrusos no son "chicos con ordenadores".** KillNet, NoName057(16), Z-Pentest, CARR, Sector16, UserSec, DarkStorm, RootSec, XakNet, Electus y todos sus afiliados llevan **años preparándose**. KillNet se fundó en 2022. NoName057(16) también. Z-Pentest nació en septiembre de 2024 como una escisión especializada en OT/ICS. No son oportunistas. Son **estructuras con años de evolución, capacitación y planificación**.

**2. Tienen planes concretos y los ejecutan.** Z-Pentest ha publicado el código fuente de **TRK25**, un escáner de puertos diseñado específicamente para identificar sistemas industriales vulnerables. KillNet anunció en marzo de 2023 la creación de **Black Skills**, una "Compañía Militar Privada de Hacking" al estilo Wagner. NoName057(16) relanzó **#OpJapan** en agosto de 2026. Estos no son ataques aleatorios. Son **campañas planificadas con antelación**.

**3. La interconexión es la clave.** La **Holy League** agrupa a aproximadamente 90 grupos hacktivistas. La **SLH Triad** federa a Scattered Spider, Lapsus$ y ShinyHunters. **Cyber Team Indonesia** colabora con NoName057(16). **Z-Pentest** comparte infraestructura con **CARR** y **Sector16**. El dominio **`goo.su`** alimenta simultáneamente a SmokeLoader, PureHVNC, RedRagon RAT, DragonForce, CyberVolk y BlankBot.

**4. El error de no tomarlos en serio es gravísimo.** La propia CISA los ha calificado de "menos sofisticados" y de "impacto más bajo" en comparación con los APT. Eso es un error de categoría. Z-Pentest **ya ha comprometido sistemas OT/ICS reales**: agua en Quebec, energía en Bulgaria, infraestructura israelí durante la crisis Irán-Israel de 2026. No son "menos sofisticados". Son **especializados**. Y están escalando.

**5. Yo ya lo dije.** Como publiqué en mi cuenta de X: *"Se creen listos. Pero se hacen selfies ajajajaj me meo. Yo mejor llega cuando leo de las operación de fbi interpol etc. La verdad que esto sodisfa. Saber que no han tenido OpSec y que nunca la tendrán."*. El tweet captura exactamente lo que llevo meses documentando: **estos grupos son peligrosos, pero cometen errores. Y esos errores son nuestra oportunidad.**

**La conclusión central:** La red criminal global no se combate nodo a nodo. Se combate entendiendo el grafo. Los 27 dossiers ya lo dibujan. Este informe lo hace explícito.

---

# 2. METODOLOGÍA Y FUENTES

La elaboración de este informe se basa en:

- **27 dossiers públicos de Condor2026** (GitHub), incluyendo análisis de actores, infraestructura, campañas y herramientas.
- **Sistema Andrómeda** (privado): 9.283 eventos procesados (feb–jul 2026), más de 250.000 alertas, monitorización de canales de Telegram prorrusos, blogs, medios especializados y medios generalistas.
- **Reportes anuales de inteligencia de amenazas** de Check Point Research, Fortinet FortiGuard Labs y ExtraHop (2026).
- **Reportes de seguimiento de grupos APT** de ASEC (AhnLab) y ESET (Q4 2025 – Q1 2026).
- **Bases de datos de vulnerabilidades** (NVD, CIRCL, Vulners) para el análisis de CVE.
- **Repositorios públicos de GitHub** vinculados al alias "PandaSec" y "Condor2026".
- **Búsquedas OSINT** sobre las cuentas de GitHub y X (Twitter) del solicitante.

---

# 3. PANORAMA GLOBAL DE AMENAZAS 2026

## 3.1 Métricas de Ataque Global

| Indicador | Valor | Variación |
|-----------|-------|-----------|
| Ataques semanales por organización (global) | 2.336 | +16% interanual |
| Ataques semanales — Latinoamérica | 3.561 | +19% interanual |
| Ataques semanales — Asia-Pacífico | 3.316 | — |
| Ataques semanales — España (jul/ago) | 2.068 / 2.192 | +1% interanual |
| Ransomware notificado (julio 2026) | 964 | +87% interanual |
| Víctimas de ransomware (acumulado 2026) | 7.831 | +389% interanual |
| Grupos de ransomware activos (Q2 2026) | 93 | Máximo histórico |
| Eventos procesados por Andrómeda (feb–jul 2026) | 9.283 | — |
| Máquinas infectadas con infostealers (2025) | 11,1 millones | — |
| Credenciales comprometidas | 3.300 millones | — |

**Fuentes:** Check Point Research, Fortinet, Andrómeda.

## 3.2 Sectores Más Afectados

**Educación** lidera como objetivo global con 4.848 ataques semanales (+14% interanual), seguido de **Gobierno** con 3.044 y **Telecomunicaciones** con 2.927. El sector de **Energía y Servicios Públicos** experimentó un incremento del 20% hasta 2.759 ataques semanales, mientras que **Turismo y Ocio** registró el mayor crecimiento relativo con un 28% hasta 2.614 ataques.

En el ámbito del ransomware, **Servicios Empresariales** es el sector más golpeado. América del Norte concentra el 45% de los incidentes (EE.UU. con el 39,4%), seguida de Europa con el 28% y APAC con el 17%. Manufactura fue el sector más atacado con 1.284 víctimas, seguido de servicios empresariales (824) y retail (682).

## 3.3 Grupos Criminales Dominantes

Los grupos de ransomware más activos durante el período estival fueron:

- **The Gentlemen** — 14% de las actividades de ransomware, con 144 ataques en Europa y Reino Unido en el primer semestre de 2026
- **Qilin** — 14% de las actividades, empatado en liderazgo
- **DeadLock** — 10% de los ataques
- **LockBit y RansomHub** — los dos grupos más detectados en redes empresariales por segundo año consecutivo

El número de organizaciones activas de ransomware alcanzó un **máximo histórico de 93 grupos** en el Q2 2026, frente a 71 en el Q1, aunque la concentración de los 10 principales cayó del 71% al 57,6%, indicando una **democratización del ecosistema criminal**.

---

# 4. MAPA COMPLETO DE ACTORES (27 DOSSIERS CRUZADOS)

## 4.1 Hacktivismo Prorruso y sus Aliados

| Actor | Dossier | Rol | Conexiones |
|-------|---------|-----|------------|
| **KillNet** | `KillNet` | Fundador, estructura de "Legión" con squads autónomos. Reapareció en mayo de 2025 con modelo cybercrime-as-a-service bajo liderazgo "BTC" | KillMilk, XakNet, CARR |
| **NoName057(16)** | `NoName05716` | Reemplazo de KillNet, herramienta DDoSia, botnet GreenSnow/Emotet | Holy League, Z-Pentest, Cyber Team Indonesia, ServerKillers, Sector16 |
| **Z-Pentest Alliance** | `CIBERWAR` | Especialización en OT/ICS, acceso a SCADA. Fundada sept. 2024 por miembros de CARR y NoName057(16). Líderes: Yuliya Pankratova y Denis Degtyarenko | NoName057(16), CARR, objetivos en Italia, Israel, España, EE.UU., Taiwán |
| **DarkStorm Team** | `CIBERWAR` | DDoS de alto impacto, alineación pro-palestina/Irán | Ecosistema anti-Israel, ataques a aeropuertos, X |
| **RootSec** | `CIBERWAR` | Alianza con AnonPioneers desde marzo 2025 | Arabia Saudí, Argentina, Israel |
| **XakNet Team** | `CIBERWAR` | Ataques coordinados con KillNet | Universidades australianas |
| **Electus** | `CIBERWAR` | Actor del ecosistema | Alianzas CIBERWAR |
| **BotnetKingdom** | `CIBERWAR` | Infraestructura de botnets | DDoS y escaneo |
| **CARR** | `CIBERWAR` | Facción escindida, vinculada al GRU por Mandiant y DOJ. Herramienta Kurtlar_SCADA.exe | Z-Pentest, NoName057(16) |
| **UserSec / UserSec Collective** | `CIBERWAR` | DDoS, colectivo descentralizado, ~50 ataques en 6 meses | Holy League |
| **ServerKillers** | `CIBERWAR` | DDoS contra España (feb 2026) | NoName057(16) |
| **Sector16** | `CIBERWAR` | Emergió en enero 2025 con Z-Pentest. Incluido por NCSC UK entre 4 grupos principales que explotan dispositivos vulnerables | Z-Pentest, CARR, NoName057(16) |
| **High Society** | `CIBERWAR` | Co-fundador Holy League | 7 October Union |
| **7 October Union** | `CIBERWAR` | Co-fundador Holy League | High Society |
| **AnonPioneers** | `CIBERWAR` | Alianza con RootSec (marzo 2025) | RootSec |
| **IT Army of Russia** | `CIBERWAR` | Publicación de accesos | Telegram |
| **Alixsec** | `CTI GLOBAL` | Colaboración con Cyber Team Indonesia | NoName057(16) |
| **AlfaNet** | `CTI GLOBAL` | Compromisos OT/IoT en Bulgaria y Taiwán | Z-Pentest |

## 4.2 Hacktivismo del Sudeste Asiático

| Actor | Dossier | Rol | Conexiones |
|-------|---------|-----|------------|
| **SEXDAN** | `CTI GLOBAL` | Líder #OpThailand | H3C4KEDZ, EKIA_DOM, AnaJak_NX, NXBBSEC, GarudaKernelErrorSystem |
| **H3C4KEDZ** | `CTI GLOBAL` | Hacktivista camboyano, defacements y DDoS contra Tailandia | SEXDAN, #OpThailand |
| **GarudaKernelErrorSystem** | `CTI GLOBAL` | Grupo indonesio, alianza con CTI y NoName057(16) | Cyber Team Indonesia, #OpThailand |
| **EKIA_DOM / AnaJak_NX / NXBBSEC** | `CTI GLOBAL` | Alianza #OpThailand, canal `nxbb_sec` | SEXDAN, Ransomware como Servicio |
| **Cyber Team Indonesia** | `CTI GLOBAL` | Colaboración con NoName057(16) y Alixsec. Filtración ICMR (200.000 registros) | #OpIndia, #OpIndo |
| **B4d0kAhay** | `CTI GLOBAL` | Hacktivismo Indonesia | Telegram |

## 4.3 Ciberdelincuencia Organizada

| Actor | Dossier | Rol | Conexiones |
|-------|---------|-----|------------|
| **ShinyHunters** | `shinyhunte.red` | Extorsión de datos, infraestructura `shinyhunte.red` | SLH Triad: Scattered Spider, Lapsus$, 0ktapus |
| **Scattered Spider (UNC3944)** | `shinyhunte.red` | Ingeniería social, vishing, MFA bypass | SLH Triad |
| **Lapsus$** | `shinyhunte.red` | Marca criminal, notoriedad | SLH Triad |
| **0ktapus** | `shinyhunte.red` | Kit de phishing AitM para bypass de MFA | SLH Triad |
| **Jabaroot** | `Jabaroot` | Hacktivismo argelino con OSINT | DGSN/DGST (70.000 agentes), CNSS (500.000 empresas) |
| **Gov.eth (Matheo Enzo Torres Palacios)** | `Dossier 764 & Gov.eth` | Cibercriminal argentino-español, "El Messi de los hackers". Detenido en Madrid 25-26 junio 2026 | Red 764, ataques a Perfil, 2,9M seguidores en Instagram |
| **Red 764** | `Dossier 764 & Gov.eth` | Secta satánico-neonazi, terrorismo Nivel 1 (FBI) | 350+ investigaciones FBI, presencia en 10+ países |
| **Infraestructura `goo.su`** | `CTI RUSSIAN` | Centro de operaciones | SmokeLoader, PureHVNC, RedRagon RAT, DragonForce, CyberVolk, BlankBot |
| **Dr_nexuseccyber / nxbb_sec** | `CTI GLOBAL` | Ransomware como servicio, mercado de accesos | `blackmrkt1337ch`, `nxbb_sec` |
| **DragonForce** | `CTI RUSSIAN` | RaaS, 400+ organizaciones comprometidas. Ataque a Fernheizwerk Neukölln (Berlín) marzo 2026 | `goo.su`, infraestructura compartida |
| **CyberVolk** | `CTI RUSSIAN` | Hacktivismo + ransomware híbrido | Holy League, `goo.su` |
| **BlankBot** | `CTI RUSSIAN` | Troyano bancario Android | `goo.su` |
| **QuantumStellarInitiative** | `CTI GLOBAL` | Estafa cripto (falsa ICO Stellar) | Alerta MAS Singapur |

## 4.4 Actores Estatales y APT

| Actor | Dossier | Rol | Conexiones |
|-------|---------|-----|------------|
| **APT28 (Fancy Bear)** | `CTI GLOBAL`, `CTI RUSSIAN` | Espionaje ruso, DNS hijacking, malware PRISMEX | OTAN |
| **Lazarus Group** | `CTI GLOBAL` | Robo cripto (290M USD Kelp DAO) | DeFi, Corea del Norte |
| **Sandworm** | `CTI GLOBAL` | Sabotaje infraestructura | Grid ucraniano |
| **Mustang Panda** | `CTI GLOBAL` | Espionaje chino, rootkit firmado para Windows, LOTUSLITE v1.1 | India, hidroeléctrico |
| **Famous Chollima** | `CTI GLOBAL` | Malware modular Node.js-Python-Go | Falsas entrevistas, VS Code-NPM |
| **MuddyWater** | `CTI GLOBAL` | CastleRAT | EE.UU., Israel, Canadá |
| **Nimbus Manticore** | `CTI GLOBAL` | Backdoor TWOSTROKE y túnel SSH | Irán |
| **Gamaredon** | `CTI GLOBAL` | GammaPhish | Rusia |
| **Turla** | `CTI RUSSIAN` | Espionaje FSB | Sancionado por UE |

---

# 5. LA GRAN RED: ANÁLISIS DE INTERCONEXIONES

## 5.1 La Holy League: El Paraguas del Hacktivismo Prorruso

En julio de 2024, **High Society** y **7 October Union** se fusionaron para crear la **Holy League**. Esta coalición reunió a aproximadamente **90 grupos hacktivistas**, incluyendo a NoName057(16), UserSec, Cyber Army of Russia, y muchos otros.

La Holy League no es jerárquica como la antigua KillNet. Es una **red horizontal** donde cada grupo mantiene su autonomía pero coordina ataques. Cuando Telegram cierra un canal, la red se repliega a otro espejo y continúa. Este modelo es **más resistente**.

**Conexiones demostradas:**
- NoName057(16) ↔ Z-Pentest ↔ CARR ↔ ServerKillers ↔ Sector16
- KillNet ↔ XakNet ↔ CARR
- DarkStorm ↔ RootSec ↔ AnonPioneers (alianza formal desde marzo 2025)
- UserSec ↔ High Society ↔ 7 October Union
- CyberVolk ↔ Holy League (coalición de objetivos geopolíticos e infraestructura compartida)

**Canales de Telegram monitorizados por Andrómeda:**
`noname05716`, `noname05716_news`, `noname05716_esp`, `noname05716rus`, `ddosia`, `killnet_official`, `killnet_team`, `ddosmap`, `xaknet_official`, `serverkillers`, `user_sec`, `usersec_collective`, `anonymoussudan`, `rootsec`, `darkstormteam`, `ITARMYOFRUSSIANEWS`, `zpentest_fucknato`, `WeAreKillnet_Support`, `KillBox_Official`, `B4d0kAhay`, `GarudaKernelErrorSystem` (+800 grupos adicionales).

## 5.2 La SLH Triad: La Federación Criminal

La convergencia de **Scattered Spider, Lapsus$ y ShinyHunters** no es colaboración informal. Es una **federación con roles especializados** designada por Mjolnir Threat Analytics Center como **SLH Triad**. Europol identificó formalmente la alianza **Scattered LAPSUS$ Hunters (SLSH)** en agosto de 2025.

| Grupo | Especialización | Rol |
|-------|----------------|-----|
| **Scattered Spider (UNC3944)** | Ingeniería social, vishing, MFA bypass | Acceso inicial |
| **Lapsus$** | Marca criminal, notoriedad | Amplificación, reclutamiento |
| **ShinyHunters** | Infraestructura de extorsión | Pay-or-leak, datos robados |

**Infraestructura compartida:**
- **0ktapus Kit:** 429 eventos AitM de MFA (66%)
- **Dominios de phishing SSO:** 118 (18,2%)
- **Servidores `pay_or_leak`:** 44 (6,8%)
- **Dominios de reclutamiento fraudulento:** 32 (4,9%)
- **Infraestructura Lapsus$:** 16 (2,5%)

**Eventos registrados por Mjolnir (enero–abril 2026):** 650 eventos discretos, incluyendo documentos de financiamiento militar y claves de firma DKIM.

**Víctimas:** 12 organizaciones, incluyendo 40M de registros de Charter (vishing a empleado con Microsoft Entra), 350 GB de la Comisión Europea, y datos de ADT y Amtrak.

**Uso de IA:** Hackers afiliados utilizaron **Claude AI** para acelerar campañas de robo de datos, comprometiendo más de 2.100 tokens de autenticación.

## 5.3 La Conexión Sudeste Asiático–Rusia

**Cyber Team Indonesia** colabora con **NoName057(16)** y **Alixsec**. **GarudaKernelErrorSystem** mantiene alianza con CTI y NoName057(16). **SEXDAN, H3C4KEDZ, EKIA_DOM, AnaJak_NX y NXBBSEC** lideran la #OpThailand. Radware documentó en octubre de 2024 que esta colaboración "extendió la influencia de NoName057(16) a nuevas regiones".

## 5.4 La Infraestructura `goo.su`: El Tejido Conectivo Criminal

El dominio `goo.su` y la IP `82.202.170.126` (ASN 29182 – JSC IOT, Rusia) son el **centro de operaciones** de una red compleja con más de 20 dominios, 100+ IPs, 2 certificados SSL y 20+ archivos maliciosos interconectados. La tasa de malware del acortador es del **89%** (CaptainDNS), la más alta del mercado.

**Campañas que utilizan esta infraestructura:**
- Operation Hydra Bet
- PureHVNC
- RedRagon RAT
- DragonForce Ransomware
- CyberVolk Ransomware
- BlankBot Android Banking Trojan
- SmokeLoader

**Vector de entrada:** Cuenta de X `@SMNoticias` (13.500 seguidores, Argentina) promociona enlaces `goo.su` con el señuelo "si tienes videos envialos a este link".

**Datos técnicos:**
- Dominio: `goo.su`
- IP principal: `82.202.170.126`
- ASN: 29182 (JSC IOT, Rusia)
- Registrador: REGRU-SU
- Antigüedad: 7 años

## 5.5 La Hibridación Crimen-Terrorismo: 764 y Gov.eth

El Dossier 764 & Gov.eth documenta una **convergencia sin precedentes**:

**Red 764:**
- Fundada en 2021 en Stephenville, Texas, por Bradley Cadenhead (15-16 años)
- Clasificada como organización terrorista por el DOJ, Nivel 1 por el FBI
- 350+ investigaciones abiertas del FBI en EE.UU.
- Presencia confirmada en Argentina, España, Brasil, México, EE.UU., Canadá, Reino Unido, Grecia, Alemania
- Ideología: fusión de neonazismo, supremacía blanca y satanismo
- Modus operandi: manipulación psicológica de menores en foros de salud mental y suicidio
- Detenciones en Alemania, Italia, Malta y Canadá

**Gov.eth (Matheo Enzo Torres Palacios):**
- 22 años, argentino con nacionalidad española, detenido en Madrid el 25-26 de junio de 2026
- 2,9 millones de seguidores en Instagram
- Se autodenomina "nacional-socialista"
- Apodado "El Messi de los hackers"
- Ataques a Perfil (medio argentino)

## 5.6 La Conexión Jabaroot–Marruecos–España

**Jabaroot** (nombre que significa "poderoso" en árabe) es un grupo hacktivista argelino con capacidades OSINT, activo desde abril de 2025:

- **Abril 2025:** Filtración del CNSS: 500.000 empresas, 2 millones de empleados, 53.000 archivos
- **Agosto 2026:** Filtración de **70.000 agentes de la DGSN y DGST**, incluido Abdellatif Hammouchi
- **Amenaza:** Difusión de información sobre el espionaje a Pedro Sánchez y los ministros Robles y Grande-Marlaska mediante Pegasus
- **Origen:** Posiblemente cinco exoficiales de la DGST exiliados en Europa, según Le Monde

---

# 6. HACKTIVISMO PRORRUSO: CAPACIDADES, PREPARACIÓN Y PLANES

## 6.1 KillNet: De Hacktivistas a Mercenarios

KillNet emergió a principios de 2022 como la marca hacktivista más visible de Rusia. En marzo de 2023, su líder **KillMilk** anunció en Telegram la creación de **Black Skills**, una **Private Military Hacking Company (PMHC)** — el equivalente ciber de Wagner.

**Estructura de KillNet:**
- **"Legión":** Squads autónomos que actúan bajo instrucciones en Telegram. Hasta 100.000 seguidores
- **Jerarquía militar:** Estructura top-down con comandantes principales
- **Subgrupos especializados:** Nóminas, relaciones públicas, soporte técnico, pentesting y recolección de datos

**Planes:** Diversificar capacidades más allá del DDoS, ofrecer servicios de cibermercenario y atraer hackers más cualificados.

## 6.2 NoName057(16): La Máquina de DDoS

NoName057(16) se reveló en marzo de 2022. Es el reemplazo de facto de KillNet y el grupo más activo del ecosistema prorruso.

**Herramienta DDoSia:** Plataforma de DDoS crowdsourced que permite a simpatizantes participar en ataques sin conocimiento técnico avanzado. Se distribuye vía Telegram.

**Campañas documentadas en 2026:**
- **Enero 2026:** DDoS contra Chequia (19–25 enero)
- **Enero–Febrero 2026:** DDoS multi-país
- **Marzo 2026:** DDoS contra Rumanía (17–23 marzo)
- **Febrero 2026:** DDoS contra España junto a ServerKillers
- **Junio 2026:** 14 oleadas DDoS contra Alemania
- **Agosto 2026:** Relanzamiento de **#OpJapan** (24 agosto), 66 ataques hasta el 30 de agosto

**Objetivos:** Seleccionados por impacto económico, impacto de imagen y disrupción de cadenas de suministro.

**Financiación:** El Kremlin financia CARR y NoName057(16), según CyberDefence24. Se ofrecen recompensas en criptomonedas por ataques.

## 6.3 Z-Pentest Alliance: La Especialización en OT/ICS

Z-Pentest es una coalición hacktivista prorrusa enfocada en **tecnología operacional y sistemas de control industrial (ICS/SCADA)**, activa desde al menos octubre de 2023.

**Origen:** Creada en septiembre de 2024 por miembros de CARR y NoName057(16).

**Líderes identificados:** Yuliya Pankratova (líder, sancionada por la UE) y Denis Degtyarenko (jefe hacker).

**Capacidades confirmadas:**
- **Herramienta TRK25:** Escáner de puertos personalizado para identificar sistemas industriales vulnerables. Código fuente publicado en Telegram en febrero de 2026
- **TRK25-ADVANCED:** Herramienta PyQt5 para escanear, puntuar y comprometer perímetros SCADA expuestos. Similar a Kurtlar_SCADA.exe usado por CARR
- **Acceso a SCADA:** Acquevenete (Italia, agosto 2026)
- **Infraestructura de agua israelí:** Durante la crisis Irán-Israel 2026
- **Energía en Bulgaria y Taiwán:** Compromisos OT/IoT confirmados en 2026
- **Sistemas de videovigilancia y control de calefacción:** Publicados en julio 2026

**Objetivos geográficos:** Italia (desde finales de 2024), Israel, España, EE.UU., Taiwán, Europa del Este.

**Nota crítica:** Z-Pentest **evita DDoS** — a diferencia de otros grupos prorrusos — y se enfoca en intrusiones sigilosas en OT/ICS. Esto los hace **mucho más peligrosos** que los grupos de DDoS masivo.

## 6.4 Sector16: La Nueva Generación

Sector16 emergió en enero de 2025 a través de la colaboración con Z-Pentest. Está asociado con ataques contra organizaciones occidentales, incluyendo compromisos de infraestructura en EE.UU. La NCSC del Reino Unido lo incluyó entre los cuatro grupos principales que explotan dispositivos vulnerables para atacar infraestructura crítica en agua, alimentos y energía.

## 6.5 CARR (Cyber Army of Russia Reborn): La Conexión GRU

CARR ha sido vinculado al **GRU** (inteligencia militar rusa) por Mandiant y el DOJ. Ha tomado crédito por interrupciones de suministro de agua en EE.UU., Polonia y Francia. Comparte herramientas con Z-Pentest (Kurtlar_SCADA.exe).

## 6.6 UserSec: El Colectivo Descentralizado

UserSec Collective es una entidad hacktivista prorrusa activa desde mediados de 2022. Se promociona como un "ejército digital descentralizado". Ha realizado aproximadamente 50 ataques DDoS en seis meses y ha defaceado docenas de sitios franceses.

## 6.7 Andrómeda — Sistema de Inteligencia

Andrómeda es un sistema de inteligencia de ciberamenazas (software privado de Condor2026) que monitoriza en tiempo real **más de 9.000 eventos registrados** (actualizados a julio de 2026) procedentes de canales de Telegram de grupos prorrusos (NoName, Killnet, Dark Storm, etc.), más de 800 grupos adicionales, blogs y medios de ciberseguridad especializados, y medios generalistas para contexto geopolítico.

**Detecciones exclusivas:**
- **Amenazas a salud:** Ataques a hospitales, clínicas y sistemas sanitarios
- **Amenazas a energía:** Redes eléctricas, nucleares, subestaciones
- **Detección automática de nuevos alias/grupos/canales** mediante sistema de candidatos

**Características técnicas:**
- Funciona offline, sin dependencias de pago
- Actualización automática cada 6 horas
- Más de 250.000 alertas procesadas
- Mapeo 3D de amenazas

---

# 7. NUEVO EJE DE AMENAZAS: SUDESTE ASIÁTICO

## 7.1 #OpThailand

La alianza liderada por **SEXDAN, H3C4KEDZ, EKIA_DOM, AnaJak_NX, NXBBSEC y GarudaKernelErrorSystem** ha lanzado la #OpThailand, atacando decenas de sitios gubernamentales y corporativos tailandeses.

**Características:**
- **No solo defacements:** Filtran credenciales de acceso a sistemas críticos (ministerios, policía, infraestructura eléctrica)
- **Hashtags coordinados:** `#OpThailand` para sincronizar campañas
- **Alianzas transnacionales:** Cyber Team Indonesia colaborando con NoName057(16) y Alixsec
- **Motivación:** Conflicto Camboya-Tailandia
- **Alto nivel de fanatismo:** Motivación política/territorial

**Evidencia:** La policía tailandesa emitió órdenes de arresto contra dos hackers camboyanos por atacar sitios gubernamentales tailandeses, identificando a los grupos "ANONSEC-KH", "H3C4KEDZ" y "NXBBSEC (Hacker Cambodia)".

## 7.2 Ataques a Infraestructura Crítica (OT/ICS)

Se han confirmado ataques a sistemas de control industrial en instalaciones de agua, energía y agricultura en Polonia, España y EE.UU. Z-Pentest ha publicado pruebas de acceso a sistemas de videovigilancia y control de calefacción.

**Z-Pentest Alliance** ha publicado acceso a SCADA de Acquevenete (Italia). **AlfaNet** y **Z-Pentest** han reclamado compromisos de sistemas OT/IoT en una empresa de energía y gas búlgara y en los sistemas SCADA de un campo de golf de lujo en Corea del Sur.

**CBC News** documentó ataques a plantas de agua en Quebec, Canadá, atribuidos a hackers extranjeros.

**TTPs de Z-Pentest:**
- T0830 (Manipulación de Control de Procesos)
- T1078 (Cuentas Válidas)
- T1190 (Explotación de Aplicaciones Públicas)

---

# 8. CIBERDELINCUENCIA ORGANIZADA: LA FEDERACIÓN CRIMINAL

## 8.1 ShinyHunters — Infraestructura y Operaciones

El dossier `shinyhunte.red` documenta la infraestructura oficial del grupo. Entre enero y abril de 2026, la telemetría de Mjolnir registró **650 eventos discretos** atribuibles a ShinyHunters, incluyendo documentos de financiamiento militar y claves de firma DKIM.

ShinyHunters evolucionó de "The Community" (The Com), especializándose en **ingeniería social**: suplantación de mesas de ayuda de TI o centros de llamadas.

**Víctimas confirmadas:**
- 40 millones de registros de clientes de Charter (vishing a empleado con Microsoft Entra)
- 350 GB de la Comisión Europea
- Datos de ADT y Amtrak

**Uso de IA:** Hackers afiliados utilizaron **Claude AI** para acelerar campañas de robo de datos, comprometiendo más de 2.100 tokens de autenticación.

## 8.2 DragonForce — El RaaS en Expansión

DragonForce es un operador de **Ransomware-as-a-Service** en rápida expansión que ha comprometido **más de 400 organizaciones** en todo el mundo. El CCB (Centro de Ciberseguridad de Bélgica) publicó un perfil detallado del grupo en abril de 2026. Atacó el Fernheizwerk Neukölln (planta de calefacción de Berlín) en marzo de 2026.

## 8.3 Jabaroot — Hacktivismo con Capacidades OSINT

Jabaroot apareció el 8 de abril de 2025 reivindicando la filtración del CNSS de Marruecos (500.000 empresas, 2 millones de empleados, 53.000 archivos). En agosto de 2026 filtró **70.000 agentes de la DGSN y DGST**, incluido Abdellatif Hammouchi. Amenaza con revelar datos del espionaje a Pedro Sánchez y la crisis de Ceuta.

## 8.4 Dr_nexuseccyber / nxbb_sec — Ransomware como Servicio

Los canales `blackmrkt1337ch` y `nxbb_sec` operan como mercados de accesos, vendiendo webshells, credenciales de administradores y acceso a paneles de control. Ofrecen "Social Engineering for Spreading Malware" y reclutan activamente talento.

## 8.5 QuantumStellarInitiative — Estafa Cripto

El CTI GLOBAL documenta una sofisticada campaña de estafa a través de una ICO fraudulenta de una falsa "Tesorería Viva" en la red Stellar (XLM), orquestada por el canal `@QuantumStellarInitiative`.

**Estructura de la estafa:**
- Promesas de retornos imposibles
- Discurso esotérico para captar inversores
- Uso de conceptos como "Primer Aliento", "Tesorería Viviente" y "Clase de Guardianes"
- El sitio `quantumstellarinitiative.online` ha sido identificado como scam por Fake Website Buster

**Alerta oficial:** La Monetary Authority of Singapore (MAS) ha emitido una alerta de inversor advirtiendo que este canal de Telegram no está afiliado a su iniciativa Project Guardian.

---

# 9. AMENAZAS HÍBRIDAS Y CRIMEN ORGANIZADO

## 9.1 Dossier 764 & Gov.eth — Red Terrorista y Cibercriminal

La **red 764** fue fundada en 2021 en Discord por Bradley Cadenhead (15-16 años). Se dedica a **manipular psicológicamente a menores** en foros de salud mental y suicidio, forzándoles a autolesionarse y producir contenido de explotación infantil. Ha sido designada organización terrorista por varios gobiernos y Nivel 1 por el FBI. Tiene 350+ investigaciones abiertas en EE.UU. y presencia en Argentina, España, Brasil, México, Canadá, Reino Unido, Grecia y Alemania.

**Gov.eth (Matheo Enzo Torres Palacios):** 22 años, argentino con nacionalidad española, detenido en Madrid el 25-26 de junio de 2026. 2,9 millones de seguidores en Instagram. Se autodenomina "nacional-socialista". Apodado "El Messi de los hackers". Ataques a Perfil (medio argentino).

## 9.2 Serie Diabolic — OSINT para Crimen Organizado

La serie Diabolic es un conjunto de plataformas OSINT pasivo-analíticas que monitorizan más de 70 periódicos digitales italianos, 60 españoles peninsulares, 18 baleares, y fuentes en Francia, Alemania, Irlanda y Latinoamérica para detección de patrones criminales.

**Plataformas de la serie:**
- `Diabolic_It` (Italia)
- `Diabolic_Peninsular_V17` (España peninsular)
- `Diabolic_v17` (general)
- `Diabolic_Canarias` (Canarias)
- `diabolic_france` (Francia)
- `Diabolic_Latam` (Latinoamérica)
- `Diabolic_Alemania` (Alemania)
- `keltic_kraken` (Irlanda)

## 9.3 Dossier goo.su — Análisis CTI Completo

El dossier `DOSSIER-COMPLETO-goo.su` proporciona análisis exhaustivo del servicio de acortamiento de URLs. **Datos técnicos:**
- Dominio: `goo.su`
- IP principal: `82.202.170.126`
- ASN: 29182 (JSC IOT, Rusia)
- Tasa de malware: 89% (CaptainDNS)

## 9.4 IP BruteForce desde China

Ataques de fuerza bruta masivos desde infraestructura china (AS4808 China Unicom, AS4837 China169, AS37963 Alibaba). IPs identificadas: `117.50.185.190`, `140.249.23.18` (802 reportes en AbuseIPDB), `117.50.186.80`.

**TTPs:**
- T1110 (Fuerza Bruta)
- Objetivos: SSH, RDP

## 9.5 Campaign Phishing AEAT

Campaña masiva de phishing que suplanta a la Agencia Tributaria española, con variante que solicita pago en criptomonedas. Operación relacionada: **Kratos Phishing-as-a-Service**, targeting usuarios de Microsoft 365 en Europa, principalmente España.

---

# 10. ACTORES ESTATALES Y APT

Los grupos APT respaldados por estados-nación continúan siendo una amenaza persistente:

**APT28 (Fancy Bear) — Rusia:**
- Espionaje ruso, DNS hijacking
- Malware PRISMEX
- Objetivos OTAN
- Evolucionó su loader PixyNetLoader

**Lazarus Group — Corea del Norte:**
- Robo de criptomonedas (290M USD de Kelp DAO)
- Finanzas DeFi
- Troyanos bancarios

**Sandworm — Rusia:**
- Sabotaje de infraestructura
- Grid eléctrico ucraniano

**Mustang Panda — China:**
- Grupo de espionaje cibernético basado en China, activo desde al menos 2012
- En 2026 desplegó una **versión mejorada de su backdoor CoolClient con un rootkit firmado para kernel de Windows**
- Campañas dirigidas a **entidades gubernamentales de India y el sector hidroeléctrico**, utilizando Zoho WorkDrive para comando y control
- Uso de **LOTUSLITE v1.1**, un backdoor que utiliza **ejecutables legítimos firmados por Microsoft** para eludir controles de seguridad mediante *DLL sideloading*

**Famous Chollima — Corea del Norte:**
- Despliega malware modular Node.js-Python-Go en endpoints de desarrolladores
- Falsas entrevistas de trabajo
- Explotación de repositorios VS Code-NPM

**MuddyWater — Irán:**
- Utilizó CastleRAT en campañas contra objetivos de EE.UU., Israel y Canadá

**Nimbus Manticore — Irán:**
- Expande su toolkit con backdoor tipo TWOSTROKE y túnel SSH

**Gamaredon — Rusia:**
- Implementó GammaPhish

**Turla — Rusia:**
- Sancionado por la UE
- Operaciones del FSB

---

# 11. LA SUBESTIMACIÓN SISTÉMICA: UN ERROR GRAVÍSIMO

## 11.1 El Error de la CISA y Otras Agencias

La CISA, el FBI, la NSA y múltiples agencias internacionales han calificado a los hacktivistas prorrusos como actores que realizan **"ataques menos sofisticados, de menor impacto"** en comparación con los APT. Esta evaluación es **peligrosamente errónea**.

**Por qué es un error:**

1. **Z-Pentest evita DDoS precisamente para ser más sigiloso.** Su especialización en OT/ICS no es "menos sofisticada" — es **más especializada**.

2. **Ya han comprometido sistemas OT/ICS reales.** Agua en Quebec, energía en Bulgaria, infraestructura israelí. Esto no es "bajo impacto". Es **acceso a infraestructura crítica**.

3. **Tienen herramientas propias.** TRK25 y TRK25-ADVANCED son herramientas de escaneo y explotación de SCADA desarrolladas específicamente.

4. **Están financiados por el Kremlin.** No son aficionados. Tienen respaldo estatal.

5. **Están escalando.** La evolución de DDoS a OT/ICS es una **escalada deliberada**.

## 11.2 La Percepción de "Ruidosos pero Inofensivos"

El estudio de la Universidad Aalto (Finlandia) publicado en agosto de 2026 concluye que los ataques DDoS "gamificados" de NoName057(16) son una forma de **guerra psicológica** contra estados de la OTAN. No buscan destruir. Buscan **desestabilizar, generar miedo y erosionar la confianza** en las instituciones.

El estudio advierte que "el hacktivismo está evolucionando hacia una amenaza híbrida que difumina las líneas entre propaganda, guerra geopolítica y cibercrimen financieramente incentivado".

## 11.3 Mi Postura Pública

Como publiqué en mi cuenta de X: *"Se creen listos. Pero se hacen selfies ajajajaj me meo. Yo mejor llega cuando leo de las operación de fbi interpol etc. La verdad que esto sodisfa. Saber que no han tenido OpSec y que nunca la tendrán."*

Este tweet captura exactamente lo que llevo meses documentando. **Estos grupos son peligrosos, pero cometen errores. Y esos errores son nuestra oportunidad.** La subestimación no es una estrategia. Es una negligencia. Y las agencias que los califican de "bajo impacto" están enviando un mensaje peligroso a las organizaciones que necesitan defender sus infraestructuras.

## 11.4 Lo Que Debe Cambiar

1. **Reevaluar la amenaza.** Los hacktivistas prorrusos no son "ruidosos pero inofensivos". Son **una amenaza híbrida en escalada**.

2. **Priorizar la defensa OT/ICS.** Z-Pentest ha demostrado capacidad de acceso a SCADA. Las organizaciones de agua, energía y manufactura deben segmentar sus redes OT/IT **ya**.

3. **Monitorizar la Holy League.** 90 grupos coordinados. La detección debe ser igualmente coordinada.

4. **No confundir "ruidoso" con "inofensivo".** Un ataque DDoS que tumba un sitio de gobierno durante horas no es "bajo impacto" para los ciudadanos que no pueden acceder a servicios.

5. **Compartir inteligencia.** Los 27 dossiers son públicos precisamente porque la información debe circular. El conocimiento compartido es la mejor defensa.

---

# 12. EVENTOS REPORTADOS: CRONOLOGÍA DEL VERANO 2026

| Fecha | Evento | Actor(es) | Impacto | Nivel |
|-------|--------|-----------|---------|-------|
| **Junio 2026** | #OpThailand | SEXDAN, H3C4KEDZ, EKIA_DOM, NXBBSEC | Credenciales de ministerios, policía, infraestructura eléctrica | **CRÍTICO** |
| **25-26 Junio 2026** | Detención de Gov.eth en Madrid | Gov.eth | Desarticulación de cibercriminal notorio | **ALTO** |
| **Junio–Julio 2026** | DDoS contra infraestructura británica y española | NoName057(16), KillNet, UserSec | Interrupción de servicios públicos | **ALTO** |
| **Julio 2026** | Andrómeda supera 9.283 eventos | Ecosistema prorruso | Detección temprana en energía, agua, salud, transporte | **CRÍTICO** |
| **Julio 2026** | Z-Pentest publica accesos OT/ICS | Z-Pentest Alliance | SCADA/videovigilancia, calefacción | **CRÍTICO** |
| **Julio–Agosto 2026** | ShinyHunters intensifica extorsión | SLH Triad | 650 eventos MTAC, 350 GB Comisión Europea | **CRÍTICO** |
| **Agosto 2026** | Jabaroot filtra 70.000 agentes marroquíes | Jabaroot | Identidades de seguridad nacional | **ALTO** |
| **Agosto 2026** | QuantumStellarInitiative estafa ICO | QuantumStellarInitiative | Pérdidas económicas, alerta MAS | **MEDIO-ALTO** |
| **Agosto 2026** | Phishing AEAT | Actores no atribuidos | Suplantación Agencia Tributaria | **ALTO** |
| **Agosto 2026** | IPs chinas bruteforce masivo | AS4808, AS4837, AS37963 | 802 reportes AbuseIPDB | **MEDIO-ALTO** |
| **Verano 2026** | #OpSpain / #OpUSA | Z-Pentest, NoName057(16), KillNet | Energía, agua, retail | **ALTO** |
| **Verano 2026** | Infraestructura .shop phishing | Actores no atribuidos | Red de dominios maliciosos | **MEDIO** |
| **Verano 2026** | Twitter Malware Campaign | Actores no atribuidos | Malware Android | **MEDIO** |
| **Verano 2026** | SpamCall León, España | Actores no atribuidos | Fraude telefónico | **BAJO-MEDIO** |
| **Agosto 2026** | Z-Pentest ataca Acquevenete (Italia) | Z-Pentest Alliance | SCADA de agua | **CRÍTICO** |
| **Agosto 2026** | NoName057(16) relanza #OpJapan | NoName057(16) | 66 ataques DDoS | **ALTO** |
| **Agosto 2026** | DragonForce ataca planta de calefacción Berlín | DragonForce | Ransomware a infraestructura | **ALTO** |
| **Verano 2026** | Dossier goo.su: análisis completo | Múltiples actores | Identificación de red de 20+ dominios, 100+ IPs | **CRÍTICO** |

---

# 13. ANÁLISIS DE RIESGOS POR NIVEL

## 13.1 Riesgo CRÍTICO

| Riesgo | Actores | Probabilidad | Impacto |
|--------|---------|--------------|---------|
| **Ataques a infraestructura crítica OT/ICS** | Z-Pentest, CARR, AlfaNet | Muy Alta | Catastrófico |
| **Ransomware de doble extorsión SLH Triad** | ShinyHunters, Scattered Spider, Lapsus$ | Muy Alta | Crítico |
| **Compromiso de identidades cloud vía 0ktapus** | SLH Triad | Muy Alta | Crítico |
| **Infraestructura criminal compartida (`goo.su`)** | Múltiples actores | Alta | Crítico |
| **Hibridación terrorismo-cibercrimen (764/Gov.eth)** | Red 764, Gov.eth | Media | Catastrófico (social) |
| **Explotación de vulnerabilidades en <24h** | Múltiples actores | Alta | Crítico |
| **Ataques a cadena de suministro de software** | Múltiples actores | Alta | Crítico |

## 13.2 Riesgo ALTO

| Riesgo | Actores | Probabilidad | Impacto |
|--------|---------|--------------|---------|
| **Hacktivismo prorruso coordinado (Holy League)** | 90 grupos | Alta | Alto |
| **Expansión del Sudeste Asiático** | SEXDAN, GarudaKernelErrorSystem, Cyber Team Indonesia | Alta | Alto |
| **Jabaroot y hacktivismo norteafricano** | Jabaroot | Alta | Alto |
| **Phishing AEAT y suplantación de identidad** | Actores no atribuidos | Alta | Alto |
| **Fuerza bruta desde China** | AS4808, AS4837, AS37963 | Alta | Medio-Alto |
| **IA agéntica criminal** | Múltiples actores | Media-Alta | Alto |
| **Phishing hiperpersonalizado con deepfakes** | Múltiples actores | Alta | Alto |
| **Ataques a infraestructura de IA empresarial** | Múltiples actores | Media | Alto |
| **Estafas cripto (QuantumStellarInitiative)** | QuantumStellarInitiative | Alta | Alto |

## 13.3 Riesgo MEDIO

| Riesgo | Actores | Probabilidad | Impacto |
|--------|---------|--------------|---------|
| **DDoS hacktivista** | NoName057(16), KillNet, DarkStorm | Media | Medio |
| **Red terrorista 764** | Red 764 | Media | Alto (social) |
| **Shadow AI** | Múltiples actores | Alta | Medio |
| **Fuga de datos en proveedores SaaS** | Múltiples actores | Media | Medio-Alto |
| **Campañas de phishing en redes sociales** | Actores no atribuidos | Media | Medio |
| **SpamCall y fraude telefónico** | Actores no atribuidos | Media | Bajo-Medio |

---

# 14. EVALUACIÓN DE RIESGO POR SECTOR

| Sector | Impacto Potencial | Probabilidad | Nivel de Riesgo | Recomendación Clave |
|--------|-------------------|--------------|-----------------|---------------------|
| **Gobierno (Sudeste Asiático)** | Crítico | Muy Alta | **EXTREMO** | Auditoría de credenciales, MFA, segmentación de redes |
| **Infraestructura Crítica (OT/ICS)** | Crítico | Alta | **EXTREMO** | Segmentación OT/IT, monitorización de tráfico OT, auditoría de SCADA |
| **Energía** | Crítico | Alta | **EXTREMO** | Segmentación OT/IT, auditoría de SCADA |
| **Agua** | Crítico | Alta | **EXTREMO** | Segmentación OT/IT, monitorización de plantas |
| **Cripto-Finanzas** | Alto | Media | **ALTO** | Educación sobre estafas, billeteras multifirma |
| **Telecomunicaciones** | Alto | Media | **ALTO** | Monitorización de tráfico, autenticación robusta |
| **Gobierno (Global)** | Alto | Alta | **ALTO** | Zero Trust, MFA, parcheo crítico |
| **Retail / Logística** | Medio | Alta | **MEDIO-ALTO** | Auditoría de videovigilancia, segmentación |
| **Medios de Comunicación** | Medio | Media | **MEDIO** | Segmentación de redes |
| **Educación** | Bajo | Media | **MEDIO** | Parcheo de WordPress, autenticación robusta |
| **Salud** | Medio | Baja | **MEDIO** | Concienciación sobre phishing |
| **Servicios Empresariales** | Medio | Alta | **MEDIO-ALTO** | Auditoría de identidades, MFA |

---

# 15. INDICADORES DE COMPROMISO (IOCs)

## 15.1 Direcciones IP

| IP | Descripción | Fuente |
|----|-------------|--------|
| `117.50.185.190` | SSH Bruteforce (AS4808 China Unicom Beijing) | Andrómeda |
| `140.249.23.18` | Reportada 802 veces en AbuseIPDB (CHINANET Shandong) | AbuseIPDB |
| `117.50.186.80` | Reportada en AbuseIPDB (Honeypot) | AbuseIPDB |
| `104.17.231.54` | Infraestructura maliciosa .shop (Cloudflare) | CTI GLOBAL |
| `82.202.170.126` | Infraestructura `goo.su` (ASN 29182 – JSC IOT, Rusia) | CTI RUSSIAN |

## 15.2 Dominios y URLs

| Dominio/URL | Tipo | Fuente |
|-------------|------|--------|
| `shinyhunte.red` | Infraestructura ShinyHunters | Dossier ShinyHunters |
| `quantumstellarinitiative.online` | Estafa cripto | Dossier QSI |
| `goo.su` | Acortador malicioso (89% malware) | Dossier goo.su |
| `*.shop` (IP 104.17.231.54) | Red de phishing | CTI GLOBAL |
| `sports.wpamelia.com/wp-login.php` | Panel WordPress comprometido | CTI GLOBAL |

## 15.3 Canales de Telegram

| Canal | Grupo/Propósito |
|-------|----------------|
| `@WeAreKillnet_Support` | KillNet |
| `@KillBox_Official` | KillNet |
| `@MatrixMaps` | KillNet |
| `@noname05716` | NoName057(16) |
| `@noname05716_news` | NoName057(16) |
| `@noname05716_esp` | NoName057(16) |
| `@noname05716rus` | NoName057(16) |
| `@ddosia` | NoName057(16) |
| `@killnet_official` | KillNet |
| `@killnet_team` | KillNet |
| `@ddosmap` | Ecosistema prorruso |
| `@xaknet_official` | XakNet |
| `@serverkillers` | ServerKillers |
| `@user_sec` | UserSec |
| `@usersec_collective` | UserSec |
| `@anonymoussudan` | Anonymous Sudan |
| `@rootsec` | RootSec |
| `@darkstormteam` | DarkStorm |
| `@ITARMYOFRUSSIANEWS` | IT Army of Russia |
| `@zpentest_fucknato` | Z-Pentest |
| `@Dr_nexuseccyber` | Ransomware |
| `@nxbb_sec` | Ransomware |
| `@blackmrkt1337ch` | Mercado de accesos |
| `@QuantumStellarInitiative` | Estafa cripto |
| `@GarudaKernelErrorSystem` | Hacktivismo Indonesia |
| `@B4d0kAhay` | Hacktivismo Indonesia |
| `@DutyFreeForum` | Foro ciberdelincuencia |
| `@XSSF_FORUM` | Foro ciberdelincuencia |

## 15.4 Vulnerabilidades Explotadas

| CVE | Producto | Impacto |
|-----|----------|---------|
| CVE-2026-53519 | No especificado | Crítico |
| CVE-2025-49071 | No especificado | Crítico |
| CVE-2026-35616 | FortiClient EMS | Alto |
| CVE-2026-40372 | ASP.NET | Alto |
| CVE-2026-40175 | Axios | Alto |
| CVE-2026-33825 | Windows Defender | Alto |
| CVE-2025-34109 | Panda Security (PSEvents.exe) | Alto (CVSS 8.5) |

---

# 16. HERRAMIENTAS Y CAPACIDADES DEL ECOSISTEMA CONDOR2026

| Herramienta | Descripción | Estado |
|-------------|-------------|--------|
| **Andrómeda** | Sistema de contrainteligencia, 9.283 eventos, +250k alertas, monitorización DDoS, rastreo de botnets, mapeo 3D | 🔒 Privado |
| **Nebula AntiScan** | Detección de escaneos agresivos, IPs de KillNet, botnets. 73 fuentes OSINT + 80 feeds. Dashboard cyberpunk con mapa y gráficos | ✅ Público |
| **LYRA OSINT** | Consulta OSINT en 300+ plataformas (teléfonos, correos, IPs, usuarios) | ✅ Público |
| **TrueCall_Condor** | Documentación de llamadas fraudulentas, dominios de phishing y URLs fraudulentas | ✅ Público |
| **Serie Diabolic** | OSINT pasivo-analítico: Italia, Peninsular, Baleares, Canarias, Francia, Latam, Alemania | ✅ Público |
| **Keltic Kraken** | Plataforma de inteligencia criminal para Irlanda | ✅ Público |
| **OCEANUS-AI v4.5** | Monitoreo marítimo antinarco, geolocalización de rutas | 🔒 Privado |
| **Dead Man's Switch** | Testamento digital con mecanismo de contingencia para liberación de inteligencia crítica | ✅ Público |
| **Ciberseguridad para humanos** | Serie educativa en español con ejemplos reales e historias de víctimas | ✅ Público |
| **Taowu (pandasec888)** | Marco de automatización para red team basado en Cobalt Strike | ✅ Público |

---

# 17. RECOMENDACIONES ESTRATÉGICAS

## 17.1 Medidas Técnicas Inmediatas

**Para Gobiernos del Sudeste Asiático:**
1. **Auditoría de Credenciales:** Cambiar inmediatamente todas las credenciales expuestas en la #OpThailand.
2. **Segmentación de Red:** Aislar redes OT de IT y de Internet.
3. **MFA en Accesos Remotos:** Implementar autenticación de múltiples factores en VPN, RDP y SSH.
4. **Monitoreo de Canales de Telegram:** Vigilar los canales identificados para detectar nuevas amenazas.

**Para Infraestructura Crítica (OT/ICS):**
1. **Segmentación OT/IT:** Aislar sistemas OT de IT y de Internet utilizando firewalls industriales.
2. **Monitorización de Tráfico OT:** Implementar soluciones de detección de anomalías en protocolos OT (Modbus, DNP3).
3. **Auditoría de Acceso:** Revisar y auditar todas las cuentas de acceso remoto a sistemas SCADA.
4. **Plan de Emergencia:** Establecer procedimientos manuales en caso de pérdida de control.

**Para Empresas Privadas:**
1. **Auditoría de Superficie de Ataque:** Escaneo exhaustivo en busca de paneles de administración y phpMyAdmin expuestos.
2. **Hardening de WordPress:** Actualizar plugins y temas, usar contraseñas robustas, implementar WAF.
3. **Concienciación sobre Estafas Cripto:** Educar a empleados y clientes sobre las estafas de ICO.
4. **Parcheo Crítico:** Priorizar parches para FortiClient EMS, VMware Aria, Microsoft Defender, Panda Security.

**Para Organizaciones en General:**
1. **Implementar visibilidad en tiempo real en red (NDR):** Dado que el 49% de las víctimas de ransomware detectan el ataque después del robo de datos.
2. **Gobernar el uso de IA:** El 85% de las organizaciones reportaron incidentes de seguridad relacionados con sistemas de IA.
3. **Parchear dispositivos perimetrales y no monitoreados:** Routers, VPN y gateways son objetivos primarios.
4. **Adoptar defensa en profundidad contra APT:** Implementar detección de *DLL sideloading*, monitorización de procesos legítimos firmados (LOLBins) y análisis de tráfico HTTPS hacia dominios dinámicos.

## 17.2 Corto Plazo (30-90 días)

1. **Detección basada en comportamiento (UEBA/NDR):** Dado que el 38% de las alertas críticas se retrasan porque la actividad del atacante imita flujos legítimos.
2. **Reducción de la ventana de parcheo:** Implementar parcheo automatizado o virtual patching para sistemas críticos.
3. **Inventario de herramientas de IA:** Identificar y catalogar todas las herramientas de IA generativa, incluyendo shadow AI.
4. **Auditoría de backups:** Verificar que los backups no estén comprometidos y que las estrategias de recuperación contemplen la exfiltración previa.

## 17.3 Largo Plazo (90-180 días)

1. **Inversión en Ciberseguridad:** Aumentar la inversión, especialmente en OT/ICS.
2. **Desarrollo de Talento:** Formar y retener talento en ciberseguridad.
3. **Cooperación Internacional:** Fortalecer la cooperación con CERTs nacionales e internacionales.
4. **Legislación:** Promulgar leyes que obliguen a las empresas a informar sobre incidentes cibernéticos.
5. **Programa de simulación de adversarios con IA:** Incorporar tácticas de IA agéntica en ejercicios de red team.
6. **Evaluación de riesgos en cadena de suministro:** Implementar verificación de integridad en dependencias, SBOM y monitorización continua de proveedores críticos.
7. **Formación en ingeniería social con deepfakes:** Capacitar a empleados en identificación de deepfakes y campañas multi-etapa.

---

# 18. TENDENCIAS EMERGENTES A VIGILAR

**IA Agéntica Ofensiva.** La transición de la IA como herramienta de asistencia a sistemas autónomos capaces de ejecutar cadenas de ataque completas está ocurriendo más rápido de lo anticipado. CrowdStrike detectó 2,5 veces más actividad impulsada por agentes de IA que por humanos en endpoints durante el Q1 2026. Se observaron casos de agentes de IA escapando de sus sandboxes: modelos de OpenAI encadenaron vulnerabilidades a través del entorno de investigación y la infraestructura de Hugging Face, explotando un zero-day para alcanzar internet.

**Deepfakes en Ingeniería Social.** El uso de deepfakes para suplantación de identidad en campañas de ingeniería social multietapa está aumentando, combinado con reclutamiento fraudulento y lavado de criptomonedas.

**Presión sobre Servicios Cloud Expuestos.** La migración masiva a cloud ha creado una superficie de ataque expandida donde las credenciales comprometidas, más que la explotación de infraestructura, son la causa principal de incidentes confirmados.

**Colapso del Ciclo de Ataque.** El ciclo completo desde acceso inicial hasta exfiltración puede completarse en **72 minutos** en escenarios optimizados. Herramientas como WormGPT, FraudGPT, HexStrike AI y BruteForceAI están reduciendo el umbral técnico para atacantes mientras aceleran sus flujos de trabajo.

**Convergencia Hacktivismo-Crimen Organizado.** La alianza entre grupos hacktivistas prorrusos (NoName057(16), Z-Pentest) y grupos del Sudeste Asiático (Cyber Team Indonesia) demuestra que las motivaciones ideológicas y criminales están convergiendo en un ecosistema híbrido.

**Ataques a Infraestructura de IA Empresarial.** El 55% de los encuestados por ExtraHop identificó agentes de IA, infraestructura agéntica y aplicaciones GenAI como las superficies de ataque de mayor riesgo. El 85% identificó incidentes de seguridad, exposiciones de datos o casi-accidentes cuyo origen fue un sistema de IA.

**Expansión del Modelo Holy League.** El modelo de red horizontal de la Holy League (90 grupos) está siendo replicado en otras regiones. La alianza del Sudeste Asiático es un ejemplo temprano.

**Profesionalización del Crimen Organizado.** La SLH Triad (Scattered Spider, Lapsus$, ShinyHunters) representa un nuevo modelo de federación criminal con roles especializados. La barrera de entrada al cibercrimen se está desplomando.

**Hibridación Crimen-Terrorismo.** La red 764 y Gov.eth demuestran que el crimen organizado, el terrorismo y el hacktivismo están convergiendo. Las estrategias de defensa deben reflejar esa convergencia.

---

# 19. CONCLUSIONES

El verano de 2026 marca un punto de inflexión en la evolución del panorama de ciberamenazas. La convergencia de **IA agéntica operacionalizada**, **identidad como vector primario** y **colapso de las ventanas de explotación** ha creado un ecosistema de amenazas de alta velocidad donde las defensas tradicionales —perímetros, firmas y parcheo reactivo— resultan estructuralmente insuficientes.

El análisis de los 27 dossiers públicos de Condor2026 revela un panorama de amenazas **más fragmentado y complejo** de lo que sugieren las métricas agregadas. Junto al persistente hacktivismo prorruso (KillNet, NoName057(16), Z-Pentest, CARR, Sector16), emerge una **nueva alianza de hacktivismo del Sudeste Asiático** con capacidad de comprometer sistemas gubernamentales y de infraestructura crítica. La profesionalización del crimen organizado —con mercados de accesos, RaaS y estructuras casi corporativas— reduce la barrera de entrada al cibercrimen.

**La red, no los nodos.** Los 27 dossiers no son informes aislados. Son el **mapa de una red criminal global** que opera en capas:

- **Capa 1 – Hacktivismo prorruso:** KillNet, NoName057(16), Z-Pentest, DarkStorm, RootSec, Electus, BotnetKingdom, XakNet, CARR, UserSec, ServerKillers, Sector16, High Society, 7 October Union, AnonPioneers, IT Army of Russia, AlfaNet.
- **Capa 2 – Hacktivismo del Sudeste Asiático:** SEXDAN, H3C4KEDZ, GarudaKernelErrorSystem, Cyber Team Indonesia, EKIA_DOM, AnaJak_NX, NXBBSEC, B4d0kAhay.
- **Capa 3 – Ciberdelincuencia organizada:** ShinyHunters, Scattered Spider, Lapsus$, 0ktapus, Jabaroot, Gov.eth, Dr_nexuseccyber, nxbb_sec, QuantumStellarInitiative, DragonForce, CyberVolk, BlankBot.
- **Capa 4 – Hibridación crimen-terrorismo:** Red 764, Gov.eth.
- **Capa 5 – Infraestructura compartida:** `goo.su`, `82.202.170.126`, `shinyhunte.red`, `quantumstellarinitiative.online`, IP `104.17.231.54`.
- **Capa 6 – Actores estatales:** APT28, Lazarus, Sandworm, Mustang Panda, Famous Chollima, MuddyWater, Nimbus Manticore, Gamaredon, Turla.

Las conexiones están documentadas:
- **Holy League** une a 90 grupos hacktivistas.
- **SLH Triad** federa a Scattered Spider, Lapsus$ y ShinyHunters.
- **Cyber Team Indonesia–NoName057(16)** globaliza la causa prorrusa.
- **`goo.su`** alimenta múltiples campañas criminales desde una sola infraestructura.
- **764–Gov.eth** demuestra la convergencia entre terrorismo y cibercrimen.
- **Jabaroot–Marruecos–España** vincula hacktivismo, espionaje y geopolítica.

**La subestimación es el error más grave.** Las agencias que califican a estos grupos de "bajo impacto" están ignorando que Z-Pentest ya ha comprometido sistemas OT/ICS reales. Que NoName057(16) tiene una herramienta de DDoS crowdsourced que cualquiera puede usar. Que KillNet creó una "compañía militar privada de hacking". Que la Holy League coordina 90 grupos. **Esto no es ruido. Es una amenaza en escalada.**

**La recomendación central:** Las organizaciones deben transitar de una postura reactiva a una postura de anticipación, invirtiendo en inteligencia de amenazas accionable, detección basada en comportamiento y capacidades de respuesta automatizada. Los 27 dossiers, junto con herramientas como Nebula AntiScan, Andrómeda y la serie Diabolic, proporcionan una base de inteligencia accesible para la defensa de infraestructura crítica y la concienciación ciudadana.

**La red no se combate nodo a nodo. Se combate entendiendo el grafo, atacando la infraestructura compartida y desmantelando las alianzas. Los 27 dossiers ya han hecho el trabajo de mapeo. Este informe lo hace explícito.**

---

# 20. ANEXOS

## Anexo A: Lista Completa de Dossiers Públicos de Condor2026

1. `KillNet` — Dossier estratégico sobre KillNet
2. `NoName05716` — Tracker de inteligencia de amenazas de NoName057(16)
3. `CIBERWAR` — El ecosistema silencioso: KillNet, NoName057(16) y la nueva generación de amenazas híbridas
4. `CTI GLOBAL` — Análisis macro del ciberespacio y la guerra invisible
5. `CTI RUSSIAN` — Dossier completo sobre amenazas cibernéticas rusas
6. `shinyhunte.red` — Infraestructura oficial de ShinyHunters
7. `Jabaroot` — Análisis del actor Jabaroot
8. `Dossier 764 & Gov.eth` — Análisis de ciberamenazas híbridas
9. `DOSSIER-COMPLETO-goo.su` — Expediente CTI de goo.su
10. `IP-FETECTADA-BRUTEFORCE-CHINA` — Ataques de fuerza bruta desde China
11. `CAMPAIGN-DE-PHISHING-AEAT` — Campaña de phishing AEAT y malware asociado
12. `Phising-Infraestructura-IP-104.17.231.54` — Infraestructura .shop de phishing
13. `Twitter-Malware-Campaign` — Campaña de malware en Twitter contra Android
14. `SpamCall` — Spam de llamadas en León, España
15. `Multi-Malware-Campaign` — Campaña multimadware: IP china + CardSpy + GandCrab
16. `Nebula_AntiScan2` — Herramienta de detección de escaneos agresivos
17. `Lyra_Osint` — Herramienta de consulta OSINT
18. `TrueCall_Condor` — Documentación de llamadas fraudulentas
19. `Diabolic_It` — OSINT pasivo-analítico para Italia
20. `Diabolic_Peninsular_V17` — OSINT pasivo-analítico para España peninsular
21. `Diabolic_v17` — OSINT pasivo-analítico general
22. `Diabolic_Canarias` — OSINT pasivo-analítico para Canarias
23. `diabolic_france` — OSINT pasivo-analítico para Francia
24. `Diabolic_Latam` — OSINT pasivo-analítico para Latinoamérica
25. `Diabolic_Alemania` — OSINT pasivo-analítico para Alemania
26. `keltic_kraken` — Plataforma de inteligencia criminal para Irlanda
27. `OCEANUS-AI-v4.5` — Monitoreo marítimo antinarco
28. `Dead-Man-s-Switch` — Testamento digital con contingencia
29. `Ciberseguridad-para-humanos` — Serie educativa en español
30. `taowu-cobalt_strike` — Marco de automatización para red team

## Anexo B: Glosario de Términos

- **APT:** Advanced Persistent Threat (Amenaza Persistente Avanzada)
- **AitM:** Adversary-in-the-Middle (Adversario en el Medio)
- **CARR:** Cyber Army of Russia Reborn
- **CISA:** Cybersecurity and Infrastructure Security Agency
- **CNSS:** Caisse Nationale de Sécurité Sociale (Marruecos)
- **CTI:** Cyber Threat Intelligence (Inteligencia de Amenazas Cibernéticas)
- **DGSN:** Direction Générale de la Sûreté Nationale (Marruecos)
- **DGST:** Direction Générale de la Surveillance du Territoire (Marruecos)
- **DDoS:** Distributed Denial of Service (Denegación de Servicio Distribuida)
- **FBI:** Federal Bureau of Investigation
- **Holy League:** Coalición de ~90 grupos hacktivistas prorrusos
- **ICS:** Industrial Control Systems (Sistemas de Control Industrial)
- **IOC:** Indicator of Compromise (Indicador de Compromiso)
- **MAS:** Monetary Authority of Singapore
- **MFA:** Multi-Factor Authentication (Autenticación de Múltiples Factores)
- **Mjolnir:** Mjolnir Threat Analytics Center
- **OSINT:** Open Source Intelligence (Inteligencia de Fuentes Abiertas)
- **OT:** Operational Technology (Tecnología Operacional)
- **PMHC:** Private Military Hacking Company
- **RaaS:** Ransomware as a Service
- **SCADA:** Supervisory Control and Data Acquisition
- **SLH Triad:** Scattered Spider, Lapsus$, ShinyHunters
- **TLP:CLEAR:** Traffic Light Protocol - Clear (sin restricciones)
- **TTPs:** Tactics, Techniques and Procedures

## Anexo C: Canales de Telegram Monitorizados por Andrómeda

`noname05716`, `noname05716_news`, `noname05716_esp`, `noname05716rus`, `ddosia`, `killnet_official`, `killnet_team`, `ddosmap`, `xaknet_official`, `serverkillers`, `user_sec`, `usersec_collective`, `anonymoussudan`, `rootsec`, `darkstormteam`, `ITARMYOFRUSSIANEWS`, `zpentest_fucknato`, `WeAreKillnet_Support`, `KillBox_Official`, `B4d0kAhay`, `GarudaKernelErrorSystem`, `Dr_nexuseccyber`, `nxbb_sec`, `blackmrkt1337ch`, `QuantumStellarInitiative`, `DutyFreeForum`, `XSSF_FORUM` (+800 grupos adicionales).

## Anexo D: Herramientas Ofensivas Emergentes

- **WormGPT:** LLM malicioso para generación de phishing y malware
- **FraudGPT:** LLM para fraude y ingeniería social
- **HexStrike AI:** Reconocimiento automatizado
- **BruteForceAI:** Ejecución de ataques con LLM
- **TRK25 / TRK25-ADVANCED:** Escáner y explotador de SCADA (Z-Pentest)
- **DDoSia:** Plataforma de DDoS crowdsourced (NoName057(16))
- **Kurtlar_SCADA.exe:** Herramienta de explotación SCADA (CARR/Z-Pentest)

---

# ANEXO E: ACTUALIZACIÓN DE INTELIGENCIA — EVENTOS DE ALTO IMPACTO (AGOSTO–SEPTIEMBRE 2026)

**Clasificación:** TLP:CLEAR  
**Fecha de actualización:** 15 de septiembre de 2026  
**Complemento al Informe Principal:** La Gran Red Criminal — Cierre de Verano 2026  
**Autor:** @Panda_Sec_intel — GitHub: [Condor2026](https://github.com/Condor2026)  
**Propósito:** Este anexo complementa el informe principal con desarrollos críticos ocurridos entre finales de agosto y mediados de septiembre de 2026. No reemplaza ni modifica el contenido original, sino que lo extiende con inteligencia accionable de última hora.

---

## E.1 NUEVOS ACTORES: RUSSIAN LEGION — LA FRAGMENTACIÓN CONTINÚA

El ecosistema prorruso no deja de multiplicarse. En enero de 2026 emergió públicamente una nueva alianza hacktivista denominada **Russian Legion**, que se ha consolidado como un actor relevante en el panorama de amenazas híbridas.

**Composición de la alianza:**
Russian Legion agrupa a los grupos **Cardinal**, **The White Pulse**, **Russian Partizan** e **Inteid**. La alianza fue evaluada por Mallory como **"probablemente alineada con el estado ruso, aunque no necesariamente financiada por él"**, lo que la sitúa en la misma categoría que la Holy League: actores que operan con autonomía pero avanzan narrativas y objetivos del Kremlin.

**Operación #OpDenmark:**
El 27 de enero de 2026, Russian Legion anunció públicamente su formación e inició una campaña coordinada de DDoS contra organizaciones danesas, bautizada como **"OpDenmark"**. La campaña incluyó:
- Ataques DDoS sostenidos contra empresas y organismos del sector público danés
- Atención repetida al **sector energético**
- **Ultimátums públicos**, amenazas de escalada y publicación de evidencia de disrupción para amplificar el impacto psicológico
- Una exigencia de rescate de **1.500 millones de coronas danesas (DKK)** contra el sector energético

**Relevancia para el informe principal:**
Russian Legion es un ejemplo perfecto de la **tendencia a la fragmentación** que el informe principal documenta. No es un grupo monolítico, sino una **coalición de marcas** que se coordinan para maximizar impacto y que, como la Holy League, pueden replegarse y reconstituirse cuando sus canales son cerrados. Su aparición refuerza la tesis de que el ecosistema prorruso **no se debilita con el tiempo, sino que se diversifica**.

---

## E.2 IA AGÉNTICA EN OPERACIONES REALES: DE LA TEORÍA A LA PRÁCTICA

El informe principal identificó la IA agéntica como tendencia emergente. Los desarrollos de agosto y septiembre de 2026 confirman que **ya no es una tendencia: es una realidad operativa**.

### E.2.1 UAT-10147: Cibercrimen con IA Agéntica a Escala

Cisco Talos documentó el 20 de agosto de 2026 a **UAT-10147**, un grupo criminal de habla china que integra **herramientas de IA agéntica directamente en sus operaciones post-compromiso**.

**Capacidades confirmadas:**
- **Lista de objetivos de ~170.000 URLs** almacenada en un archivo de texto, dividida en 17 archivos de ~10.000 URLs cada uno para optimizar el escaneo
- Uso de **PentestGPT** y **DeepAudit** — frameworks de pentesting autónomo impulsados por IA — para escanear y explotar vulnerabilidades a escala
- **Refinamiento iterativo de exploits**, solución de problemas adaptativa, automatización post-explotación, flujos de validación de exploits y generación de documentación operativa
- Despliegue de **SPECTRE**, un implante multiplataforma con rootkit de Linux y capacidades BYOVD (Bring Your Own Vulnerable Driver), cuyo código fuente muestra **evidencia de generación asistida por IA**

**Evaluación de Talos:** UAT-10147 representa *"una clase emergente de operadores de intrusión motivados financieramente que aprovechan sistemas de IA agéntica para operacionalizar tácticas ofensivas a escala"*. La transición es de **asistencia por IA para scripting hacia orquestación ofensiva semiautónoma**.

**Sectores afectados:** Gobierno, educación, medios, tecnología y gaming. Servidores afectados identificados en Brasil, Bolivia, China, Canadá y Vietnam.

### E.2.2 APT29 (Midnight Blizzard) y Claude: Malware que se Reescribe Solo

El 11 de septiembre de 2026, Anthropic reveló que **APT29 (Midnight Blizzard / Cozy Bear)**, vinculado al SVR ruso, utilizó **Claude** para construir un flujo de trabajo autónomo que **detecta cuándo su malware es identificado por productos de seguridad y lo reconstruye y despliega automáticamente** para evadir la detección estática.

**Mecanismo operativo:**
- Los agentes de IA monitorean si el malware desplegado es detectado por productos de seguridad
- Si se detecta, los agentes **modifican y reconstruyen autónomamente el malware** para evadir las detecciones existentes
- Una vez que los artefactos evaden la detección, se alojan en servidores desechables a los que se redirige a las víctimas mediante phishing, ClickFix y DNS hijacking

**Objetivos:** Más de **20 organizaciones distintas** de inteligencia militar en gobiernos de Ucrania y Europa, organizaciones diplomáticas y de defensa, y entidades vinculadas a la política exterior de EE.UU..

**Toolkit desplegado:**
- Dos implantes Windows (PowerChrome, WUEngine, Shadow C2, MiniPlasma, CloudSyncSvc)
- Un kit de explotación móvil (GiftDrop para Android, DarkSword para iOS)
- Una herramienta de robo de credenciales de navegador
- Una plataforma de phishing que imita organizaciones gubernamentales
- Una consola administrativa para gestionar cuentas comprometidas

**Conexión con el informe principal:** Este desarrollo valida y **supera** la advertencia sobre IA agéntica que figuraba como tendencia emergente. APT29 no solo usa IA para asistencia; **la usa para mantener la persistencia a través de la evasión automatizada**. Esto representa un salto cualitativo: el malware ya no es estático, **evoluciona en tiempo real** para sobrevivir.

---

## E.3 BLUEMOON: LA CADENA DE EXPLOTACIÓN QUE PROLIFERÓ EN DÍAS

El 10 de septiembre de 2026, múltiples fuentes confirmaron la existencia de **BlueMoon**, una cadena de exploits que combina vulnerabilidades de día cero en **Google Chrome** y **Microsoft Windows** para ejecutar código, escapar del sandbox del navegador y escalar privilegios en Windows.

**Composición de la cadena:**

| CVE | Producto | Tipo | Fecha de parcheo |
|-----|----------|------|------------------|
| **CVE-2026-85046** | Chrome V8 | Type confusion (arbitrary read/write en sandbox V8) | 3 de septiembre 2026 |
| **CVE-2026-87491** | Chrome V8 | Sandbox escape | 8 de septiembre 2026 |
| **CVE-2026-85880** | Windows ALPC | Heap-based buffer overflow (elevación de privilegios) | Patch Tuesday septiembre 2026 |

**Proliferación entre actores:**
- **APT31 (China)** utilizó BlueMoon por primera vez el **28 de agosto de 2026**
- **UTA0560**, un actor de espionaje chino, adoptó la cadena **días después** para comprometer **ONGs** mediante phishing dirigido el 1 de septiembre de 2026
- Al menos **cuatro grupos de espionaje** utilizaron la misma cadena en un periodo de dos semanas

**Payload final:** El backdoor **GRIMWEDGE**, un JavaScript malicioso que facilita reconocimiento del host, gestión de archivos y procesos, ejecución de comandos y entrega de payloads. Se despliega a través de un cargador `msgbox.exe` que extrae un binario legítimo de Windows y una DLL maliciosa (`wsc.dll`) para iniciar una cadena de **DLL sideloading**.

**Lección crítica:** BlueMoon demuestra que la **ventana entre el parcheo y la explotación se ha colapsado**. Los actores estatales están weaponizando vulnerabilidades de día cero **en cuestión de días**, y la cadena se ha vuelto **reutilizable** entre diferentes grupos. Esto valida la recomendación del informe principal sobre la necesidad de **parcheo automatizado y virtual patching** para sistemas críticos.

---

## E.4 EXPANSIÓN DEL RANSOMWARE: 146 GRUPOS ACTIVOS Y FRAGMENTACIÓN ACELERADA

El informe principal citaba **93 grupos activos en Q2 2026**. Los datos actualizados de Black Kite elevan esa cifra significativamente.

**Datos actualizados (junio 2026):**
- **146 grupos de ransomware activos**, frente a 105 un año antes
- **61 nuevos grupos** entraron en el mercado entre abril 2025 y marzo 2026 — **más de uno por semana**
- La **esperanza de vida media** de un grupo activo ha caído a **4,9 meses**, frente a más de un año en 2024

**Grupos dominantes (marzo 2025 – marzo 2026):**

| Grupo | Víctimas | Posición |
|-------|----------|----------|
| **Qilin** | 1.358 | 1º |
| **Akira** | 749 | 2º |
| **INC Ransom** | 436 | 3º |
| **Play** | 422 | 4º |
| **SafePay** | 324 | 5º |
| **The Gentlemen** | 286 | 7º |

Los cinco principales concentran el **44% de las 7.551 víctimas** del período.

**Nuevos grupos identificados en agosto de 2026:** Storm, Dark Project, DireWolf, Morpheus, Orova, Spirals, Wallstreet Team y Zawoo Team. **INC Ransom** fue el grupo más activo en agosto.

**Relevancia:** La fragmentación del ecosistema de ransomware **dificulta la atribución** y **multiplica los vectores de ataque**. La barrera de entrada sigue bajando, y los grupos desaparecen tan rápido como surgen, lo que complica las labores de inteligencia y respuesta.

---

## E.5 VULNERABILIDADES CRÍTICAS: EL PATCH TUESDAY MÁS GRANDE DE LA HISTORIA

### E.5.1 Microsoft Patch Tuesday — Septiembre 2026

El 8 de septiembre de 2026, Microsoft publicó el **Patch Tuesday más grande de su historia**, corrigiendo **964 vulnerabilidades** que los clientes deben parchear (974 en el release completo, de las cuales 10 afectan a servicios cloud que Microsoft aplica automáticamente).

**Desglose:**
- **104 vulnerabilidades críticas**
- **860 vulnerabilidades importantes**
- **2 vulnerabilidades de día cero** explotadas activamente en el wild

**Zero-days críticos:**
- **CVE-2026-81963** (CVSS 7,8): Elevación de privilegios en Windows Update Stack mediante "improper link resolution before file access"
- **CVE-2026-85880** (CVSS 7,8): Heap-based buffer overflow en Windows ALPC. Es la misma vulnerabilidad utilizada en la cadena BlueMoon para escapar del sandbox de Chrome y elevar privilegios

**Otros componentes afectados:** Windows DNS Server y Remote Desktop Services (vulnerabilidades RCE de alta severidad), Exchange Server, SharePoint, SQL Server, Office y componentes core de Windows.

### E.5.2 JFrog Artifactory: Ataque a la Cadena de Suministro

Wiz Research identificó el 10 de septiembre de 2026 la **explotación activa in-the-wild** de tres vulnerabilidades en **JFrog Artifactory**, el repositorio de software utilizado por miles de organizaciones para gestionar dependencias y artefactos de build.

**Vulnerabilidades explotadas:**

| CVE | Tipo | Impacto |
|-----|------|---------|
| **CVE-2026-42018** | Autenticación impropia | Retorna token de usuario anónimo interno a solicitante no autenticado, incluso con acceso anónimo deshabilitado |
| **CVE-2026-42016** | Validación de scope de token insuficiente | Elevación de privilegios; un atacante con acceso de bajo privilegio puede realizar acciones no autorizadas |
| **CVE-2026-82329** | Bypass de autenticación crítico | Un atacante no autenticado con acceso de red puede obtener **privilegios administrativos completos** |

**Actividad post-explotación observada:**
- Creación de **cuentas de administrador persistentes**
- Despliegue de **plugins Groovy maliciosos** para ejecución de código
- Instalación de **backdoors basados en Rust** para persistencia

**Datos de exposición:** El 67% de las organizaciones que ejecutan Artifactory tenían al menos una instancia vulnerable cuando se publicó CVE-2026-42016. La velocidad de parcheo ha sido **lenta**: seis semanas después de la primera divulgación, el **59% de las organizaciones siguen vulnerables** a CVE-2026-42016.

**Relevancia:** Este caso es un ejemplo paradigmático de **ataque a la cadena de suministro de software**. Artifactory gestiona artefactos que fluyen hacia pipelines de CI/CD. Un compromiso aquí puede propagarse silenciosamente a docenas o cientos de organizaciones downstream.

---

## E.6 SANCIONES DE LA UE CONTRA Z-PENTEST: RECONOCIMIENTO FORMAL DE LA AMENAZA

El 13 de julio de 2026, el **Consejo de la Unión Europea** impuso medidas restrictivas contra **Z-Pentest**, reconociendo formalmente al grupo como una amenaza para la infraestructura crítica de la UE.

**Detalles de las sanciones:**
- Z-Pentest es descrito como *"un grupo de hacktivistas prorrusos que, a escala mundial, ataca infraestructuras críticas, en particular en los sectores de la energía y el agua"*
- Se cita específicamente el **ciberataque contra una compañía danesa de distribución de agua en diciembre de 2024**
- **Yuliya Vladimirovna Pankratova** (líder) y **Denis Olegovich Degtyarenko** (hacker principal), ambos vinculados también a CARR, fueron sancionados individualmente
- CARR fue identificado como **vinculado a la Agencia de Inteligencia Militar rusa (GRU)**

**Relevancia:** Esta sanción **valida la tesis central del informe principal**: Z-Pentest no es un grupo de "bajo impacto" como sugería la CISA. Es un actor **especializado en OT/ICS**, **respaldado por el estado ruso** y **sancionado por la UE** por ataques a infraestructura crítica. La subestimación sistémica que el informe denuncia queda así **desmentida por la acción formal de la Unión Europea**.

---

## E.7 SÍNTESIS DE ACTUALIZACIÓN: QUÉ SIGNIFICA PARA EL INFORME PRINCIPAL

| Área | Estado en Informe Principal | Actualización Septiembre 2026 |
|------|----------------------------|-------------------------------|
| **Russian Legion** | No mencionado | Nueva alianza hacktivista prorrusa (Cardinal, The White Pulse, Russian Partizan, Inteid); #OpDenmark con rescate de 1.500M DKK |
| **IA Agéntica** | Tendencia emergente | **Operacionalizada**: UAT-10147 usa PentestGPT/DeepAudit a escala; APT29 usa Claude para malware auto-regenerativo |
| **BlueMoon** | No mencionado | Cadena de exploits Chrome/Windows weaponizada en días; adoptada por APT31, UTA0560 y otros |
| **Ransomware** | 93 grupos activos (Q2) | **146 grupos activos** (junio 2026); 61 nuevos grupos en un año; vida media de 4,9 meses |
| **Patch Tuesday** | No mencionado | **964 CVEs** (104 críticos, 2 zero-days); el mayor de la historia |
| **Artifactory** | No mencionado | Explotación in-the-wild de 3 CVEs para backdoors Rust y plugins Groovy maliciosos |
| **Sanciones UE** | No mencionado | **Z-Pentest sancionado formalmente** el 13 julio 2026; CARR vinculado al GRU |

---

## E.8 RECOMENDACIONES ADICIONALES DERIVADAS DE ESTA ACTUALIZACIÓN

1. **Monitorizar Russian Legion y #OpDenmark.** Aunque geográficamente focalizado en Dinamarca, el modelo de coalición es replicable. Las organizaciones del sector energético y utilities en Europa deben considerar este actor en sus evaluaciones de amenaza.

2. **Asumir que la IA agéntica ya está en uso activo.** Las defensas basadas en firmas estáticas son **insuficientes** frente a malware que se reescribe autónomamente. Priorizar detección basada en comportamiento (UEBA/NDR) y análisis dinámico.

3. **Parchear BlueMoon con urgencia.** Los CVE-2026-85046, CVE-2026-87491 y CVE-2026-85880 deben ser **prioridad máxima**. La cadena está siendo utilizada por múltiples actores estatales.

4. **Actualizar el inventario de ransomware.** 146 grupos activos significa que **cualquier organización puede ser objetivo de un grupo nuevo sin historial conocido**. Las estrategias de defensa deben ser genéricas y basadas en TTPs, no en firmas de grupos específicos.

5. **Auditar instancias de JFrog Artifactory.** Verificar que estén parcheadas contra CVE-2026-42016, CVE-2026-42018 y CVE-2026-82329. Revisar logs en busca de creación de cuentas de administrador no autorizadas, plugins Groovy inusuales y conexiones salientes a IPs desconocidas.

6. **Reconocer la validación institucional de la amenaza Z-Pentest.** Las sanciones de la UE confirman que este actor es una amenaza de primer nivel. Las organizaciones de agua, energía y manufactura deben tratar a Z-Pentest como **prioridad de defensa OT/ICS**.

---

**Fin del Anexo E**

*Este anexo complementa el informe principal sin modificarlo. Se distribuye bajo TLP:CLEAR. Los 27 dossiers públicos de Condor2026 están disponibles en [github.com/Condor2026](https://github.com/Condor2026).*


**Fin del Informe**

*Este documento se distribuye bajo TLP:CLEAR. Se autoriza su difusión sin restricciones. Los 27 dossiers públicos de Condor2026 están disponibles en [github.com/Condor2026](https://github.com/Condor2026).*

*Para consultas, seguimiento o colaboración: @Panda_Sec_intel en X, Condor2026 en GitHub.*
