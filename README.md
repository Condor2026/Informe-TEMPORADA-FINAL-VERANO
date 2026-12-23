# INFORME DE INTELIGENCIA DE AMENAZAS CIBERNÉTICAS (CTI)
## La Gran Red Criminal: Análisis de Interconexiones, Capacidades y Planes — Cierre de Verano 2026
![Condor2026](INFOGRAFIA.jpg)

**Clasificación:** TLP:CLEAR  
**Autor:** @Panda_Sec_intel — GitHub: [Condor2026](https://github.com/Condor2026)  THREATINTEL
**Fecha:** 15 de septiembre de 2026  
**Fuentes primarias:** 27 dossiers públicos de Condor2026 (KillNet, NoName057(16), CIBERWAR, CTI GLOBAL, CTI RUSSIAN, Jabaroot, ShinyHunters, Dossier 764 & Gov.eth, serie Diabolic, Keltic Kraken, goo.su, entre otros), Sistema Andrómeda (9.283 eventos, feb–jul 2026).  
**Fuentes secundarias:** Check Point Research, Fortinet, Flashpoint, ESET, ExtraHop, CERT-EU, NCSC, CISA, Mjolnir Threat Analytics Center, Cyble, Mallory, Radware, WEF, CyberProof, NTT DATA, PwC, Panda Security.

[![CTI](https://img.shields.io/badge/CTI-Inteligencia%20de%20Amenazas-blue.svg)]()
[![OSINT](https://img.shields.io/badge/OSINT-Investigacion%20Abierta-informational.svg)]()
[![Hacktivismo](https://img.shields.io/badge/Hacktivismo-Analisis-red.svg)]()
[![Ciberdelincuencia](https://img.shields.io/badge/Ciberdelincuencia-Organizada-black.svg)]()
[![Ransomware](https://img.shields.io/badge/Ransomware-Amenazas-critical.svg)]()
[![APT](https://img.shields.io/badge/APT-Actores%20Avanzados-orange.svg)]()
[![Ciberespionaje](https://img.shields.io/badge/Ciberespionaje-Inteligencia-darkblue.svg)]()
[![Hacktivismo Prorruso](https://img.shields.io/badge/Hacktivismo%20Prorruso-Analisis-red.svg)]()
[![Amenazas Hibridas](https://img.shields.io/badge/Amenazas%20Hibridas-Geopolitica-purple.svg)]()
[![Geopolitica](https://img.shields.io/badge/Geopolitica-Analisis-yellow.svg)]()
[![Threat Actor Mapping](https://img.shields.io/badge/Threat%20Actor%20Mapping-CTI-teal.svg)]()
[![Infraestructura Criminal](https://img.shields.io/badge/Infraestructura%20Criminal-Analisis-black.svg)]()
[![Cibercrimen Financiero](https://img.shields.io/badge/Cibercrimen%20Financiero-Analisis-green.svg)]()
[![Supply Chain](https://img.shields.io/badge/Supply%20Chain-Security-blue.svg)]()
[![Vulnerabilidades](https://img.shields.io/badge/Vulnerabilidades-Analisis-orange.svg)]()
[![IOC](https://img.shields.io/badge/IOC-Indicators-blueviolet.svg)]()
[![Analisis de Riesgos](https://img.shields.io/badge/Analisis%20de%20Riesgos-CTI-success.svg)]()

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

![Condor](infografia2.jpg)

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

La serie Diabolic es un conjunto de plataformas OSINT pasivo-analíticas que monitorizan más de 70 periódicos digitales Europeos, italianos, 60 españoles peninsulares, 18 baleares, y fuentes en Francia, Alemania, Irlanda y Latinoamérica para detección de patrones criminales y cybercriminales.

**Plataformas de la serie:**
- `Diabolic_It` (Italia)
- `Diabolic_Peninsular_V17` (España peninsular)
- `Diabolic_v17` (general)
- `Diabolic_Canarias` (Canarias)
- `diabolic_france` (Francia)
- `Diabolic_Latam` (Latinoamérica)
- `keltic_kraken` (Irlanda)
- `Diabolic_Europe` (Europa)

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

![Condor2026](infografia.jpg)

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
---

**PLus Andromeda Scrapin pasivo**

# ESPECIAL FINAL VERANO CTI BY Condor2026

**INFORME COMPLETO — ANÁLISIS NARRATIVO DE INTELIGENCIA**  
**Fuente:** `andromeda (12).json` — scraping completo  
**Registros:** 2.658 entradas  
**Periodo:** 2023-02 → 2026-05  
**Autor:** Condor2026  
**Clasificación:** CTI / OSINT / Threat Intelligence  
**Sesgo:** Ninguno. Se explica lo que dicen, lo que hacen y lo que queda documentado.

---

# PARTE I — LO QUE DICE CADA GRUPO (NARRATIVA REAL)

## 1. PersyPCP — `@persy_pcp`

**Registros:** 2 (IDs 1-2)  
**Suscriptores:** 7  
**Fechas:** 2026-04-28

**Lo que dicen:**

- **ID 1:** "Canal creado" (Channel created) — 2026-04-28 12:56:22
- **ID 2:** "🟡 This community is now protected by Collab.Land Token-gate your community and verify members automatically. Click below to verify your wallet and gain access." — 114 views

**Análisis:** Canal recién creado con protección Collab.Land (típico de comunidades cripto/web3). La mención a "verify your wallet" es **vector clásico de drenaje de wallets**. No hay más actividad registrada. **Riesgo: MEDIO** — wallet drainer potencial.

---

## 2. DmitryRansom — `@DmitryRansom`

**Registros:** 2 (IDs 3-4)  
**Suscriptores:** 2  
**Fechas:** 2026-05-19

**Lo que dicen:**

- **ID 3:** "Canal creado" — 2026-05-19 18:27:30
- **ID 4:** "perfil novo - @DmitryRansomReserva" — 21 views

**Análisis:** Canal de ransomware en fase embrionaria. Solo 2 suscriptores. Redirige a `@DmitryRansomReserva` como canal de respaldo. **Riesgo: BAJO actualmente, MEDIO potencial** — está montando infraestructura.

---

## 3. LunarisSec — `@lunarisS3C` y `@lunarissecchat`

**Registros:** 2 (IDs 5-6)  
**Suscriptores:** 603  
**Fechas:** 2025-07-02 → 2026-02-27

**Lo que dicen:**

- **ID 5:** "Canal creado" — nombre `LunarisSec #Banned`
- **ID 6:** "🌐 Join new chat : https://t.me/lunarissecchat" — 638 views

**Análisis:** Grupo con 603 suscriptores, **baneado** de Telegram. Migración a chat alternativo. El nombre "LunarisSec #Banned" indica que ya fue suspendido una vez y se reconstruye. **Riesgo: MEDIO** — resiliencia operativa demostrada.

---

## 4. Hackers_store0Cyberi1 → Ttt

**Registros:** 5 (IDs 7-12)  
**Suscriptores:** 46  
**Fechas:** 2025-11-06 → 2025-12-14

**Lo que dicen:**

- **ID 7:** Canal creado. Nombre: `Ttt`. Descripción en ruso: *"Привет@durov Этот канал не нарушает закон. И в нем нет порнографических и грубых постов. пожалуйста, обратите внимание! Официальный канал в@Telegram Без спама"* — **"Hola @durov. Este canal no viola la ley. No tiene posts pornográficos ni groseros. ¡Atención! Canal oficial en @Telegram. Sin spam"**
- **ID 8:** "عه سلام" → "La paz sea con él" (en árabe/farsi)
- **ID 9:** "چی دوست دارید براتون بزارم" → "¿Qué quieres que publique para ti?" (farsi)
- **ID 10:** "Channel name was changed to « Ttt »"
- **ID 11:** Mensaje completo a @durov en ruso + inglés
- **ID 12:** "Ttt pinned « Hola @durov. Este canal no infringe la ley... »"

**Análisis:** Canal que **invoca directamente a Pavel Durov** para evitar baneo. Cambia de nombre constantemente. Contenido en farsi, ruso, árabe. Es un **canal de venta de datos/hackeos** que se disfraza de "legal". La mención a "Sin spam" es irónica. **Riesgo: MEDIO** — actividad de venta clandestina.

---

## 5. privetOTof223 — `@privetOTof223`

**Registros:** 2 (IDs 13-14)  
**Suscriptores:** 965  
**Fechas:** 2025-01-07 → 2026-05-09

**Lo que dicen:**

- **ID 13:** Canal creado. Nombre: `ㅤ` (carácter invisible)
- **ID 14:** **Mensaje de 382 views** — Felicitación del 9 de mayo (Día de la Victoria soviética), contenido **profundamente prorruso**: *"Felicitaciones a todos por el 9 de mayo... honramos la memoria de quienes defendieron a nuestros abuelos y padres de los fascistas... 27 millones de personas... Fue la URSS la que pagó un precio tan alto... No acabamos con los nazis en 1945, tenemos que acabar con ellos ahora. Además, ahora, además del enemigo externo, también tenemos muchos enemigos dentro del país que están tratando de destruirlo"*

**CAMPO: `amenaza_salud: true`, `palabras_salud: ["uci"]`**

**Análisis:** Canal con 965 suscriptores, nombre invisible, contenido **narrativa de guerra híbrida rusa**. Mezcla patriotismo soviético con llamada a "acabar con enemigos internos". La palabra "uci" (Unidad de Cuidados Intensivos) activa la alerta de salud, probablemente por coincidencia semántica con "uci" en ruso. **Riesgo: MEDIO** — propaganda + posible reclutamiento.

---

## 6. XSSF Forum — `@xssf_forum`

**Registros:** 20+ (IDs 15-35, 85-89, 289)  
**Suscriptores:** 673 – 724  
**Fechas:** 2026-05-18 → 2026-05-28

**Lo que dicen:**

### Infraestructura declarada:
- **ID 15:** `WEB: XSSF.NET / XSSF.RU / XSSF.IS TOR: xssfnet2env65wnrlixkn4io3gzukirz7w767gdilk64iq6dg33jwsad.onion` — 266 views
- **ID 30:** Actualizaciones 21/05/2026 — recuperación de cuenta por clave
- **ID 85-89:** Actualizaciones 27/05/26: notas autodestructivas, cambio de avatar, mute anti-spam, secciones cerradas
- **ID 289:** Canal del foro `T.ME/XSSF_FORUM`, canal `T.ME/ITARMYOFRUSSIANNEWS`

### Contenido publicado (traducción):
- **ID 16:** "Nueva estafa de phishing en Roblox Media. Investigadores de F6 descubrieron esquema bajo marca **BloxTools**. Robo de cookie `.ROBLOSECURITY`. Los estafadores ofrecen herramientas para 'hackear' Roblox, copiar juegos, accesorios y cuentas" — 270 views
- **ID 18:** "Qué se les ocurrió a los estafadores telefónicos. Ministerio del Interior de Rusia advirtió sobre esquema de fraude telefónico usando 'fondo de reserva de la Federación Rusa'. Víctimas convencidas de que sus ahorros ya no les pertenecen" — 272 views
- **ID 19:** **"Vulnerabilidad crítica en servidor de correo Exim. CVE-2026-45185, también conocida como Dead.Letter. CVSS 9.8. Afecta servidores con GnuTLS. Permite a atacante no autenticado ejecutar código arbitrario"** — 737 views
- **ID 20:** "[GUÍA] Phishing para los más pequeños (Parte 1. Evilginx). Infraestructura completa para phishing. Primera parte: instalar y configurar sitio de phishing. Segunda: correo directo mediante Gophish" — 257 views
- **ID 21:** "Starlink recopila geoposición con precisión de metros. Investigación de Haaretz. Empresas israelíes TargetTeam y Rayzone venden herramientas..." — 742 views
- **ID 23:** "¿Cuánto ganan realmente los hackers? Filtración de chats internos del grupo **The Gentlemen**. Investigadores Ransom-ISAC, KELA y Check Point Research obtuvieron acceso a correspondencia, infraestructura y negociaciones. 22 salas Rocket.Chat, 3.300+ mensajes, 66+ víctimas" — 281 views
- **ID 24:** Actualizaciones 20/05/2026
- **ID 25:** **"GitHub confirmó el hackeo. 3.800 repositorios internos comprometidos después de que un empleado instalara extensión maliciosa para VS Code. TeamPCP afirma haber robado código interno de GitHub Trivy, Checkmarx, OpenAI y ahora GitHub"** — 238 views
- **ID 27:** "**EvilWorker** es otro análogo de evilginx. Framework AiTM de código abierto. Usa Service Workers para interceptar tráfico. Más autónomo y simple que Evilginx2" — 235 views
- **ID 28:** "Selección de herramientas para trabajar con **AD NETWORK**. FindUnusualSessions: `https://github.com/p0dalirius/FindUnusualSessions`. Detecta sesiones activas, resalta inusuales" — 230 views
- **ID 29:** "**Kerberoasting** es la forma más perezosa de administrar dominios después de la explotación. Ataque a cuentas de servicio en Active Directory. Tickets Kerberos para fuerza bruta offline. Cuentas de servicio con contraseñas como `Spring2023!` no han desaparecido" — **617 views**
- **ID 31:** "**SSRF a RCE a través de Redis**: cadena de ataques a la nube. En arquitectura de microservicio, SSRF funciona como proxy. API-gateway, backend, Redis o Memcached" — 225 views
- **ID 32:** "**DGA para el Malware más pequeño**. Cómo construir botnet imposible de matar. Domain Generation Algorithm. El bot genera dominios uno a uno e intenta conectarse" — 173 views
- **ID 33:** "**Mix Base x2000 Bases válidas**. Distribución de mezclas eternas. Se vendió hace horas" — 177 views — **`amenaza_salud: true`, `palabras_salud: ["uci"]`**
- **ID 34:** "**Bases de datos válidas de Hotmail x4370**. Base vendida hace horas" — 385 views — **`amenaza_salud: true`, `palabras_salud: ["uci"]`**
- **ID 87:** "777 usuarios en el foro" — 282 views
- **ID 88:** "RAMP, XSS, LeakBase cayeron: almacenaron registros y billeteras centralizadas. XSSF es una nueva plataforma. ¡Trabajamos diferente!" — 279 views

**Análisis:** **XSSF es un foro de hackeo ruso activo con 724 suscriptores en Telegram y presencia .onion.** Publican:
- Guías de phishing (Evilginx, EvilWorker, Gophish)
- CVEs críticos (Exim Dead.Letter)
- Técnicas AD (Kerberoasting, FindUnusualSessions)
- Ataques cloud (SSRF→RCE vía Redis)
- Malware (DGA)
- Venta de bases de datos (Hotmail 4.370 registros, Mix Base x2000)
- Análisis de The Gentlemen y TeamPCP
- Noticias de Starlink, Roblox, Exim

**Canal de Telegram de XSSF:** `@xssf_forum`  
**Canal asociado:** `@ITARMYOFRUSSIANEWS`  
**Riesgo: ALTO** — es infraestructura activa de formación y distribución.

---

## 7. The Gentlemen — vía XSSF

**Registros:** 1 (ID 23)  
**Fecha:** 2026-05-19

**Lo que dicen:**

*"¿Cuánto ganan realmente los hackers? La filtración de chats internos del grupo The Gentlemen reveló cómo funciona el mercado moderno de ransomware sin hermosas leyendas sobre los 'hackers de élite'. Los investigadores Ransom-ISAC, KELA y Check Point Research obtuvieron acceso a correspondencia, infraestructura y detalles de las negociaciones del grupo. Los datos filtrados contenían:*
- *22 salas Rocket.Chat*
- *más de 3.300 mensajes*
- *información sobre al menos 66 víctimas*
- *..."*

**Análisis:** Filtración **real** documentada por tres firmas de seguridad. No es propaganda. **The Gentlemen** operaba con infraestructura Rocket.Chat, tenía 66+ víctimas y 3.300+ mensajes filtrados. **Riesgo: ALTO** — grupo ransomware activo y documentado.

---

## 8. TeamPCP — vía XSSF

**Registros:** 2 (IDs 25-26)  
**Fecha:** 2026-05-20

**Lo que dicen:**

*"GitHub confirmó el hackeo. 4000 repositorios cerrados y un precio de 50 mil dólares. TeamPCP afirma haber robado código interno de GitHub Trivy, Checkmarx, OpenAI y ahora GitHub. La cadena de ataques de alto perfil TeamPCP ha añadido un nombre importante. GitHub ha confirmado que aproximadamente 3.800 repositorios internos se han visto comprometidos después de que un empleado de la empresa instalara una extensión maliciosa para VS Code. Anteriormente, el grupo de hackers TeamPC..."*

**Análisis:** **3.800 repositorios internos de GitHub comprometidos.** El vector fue una **extensión maliciosa de VS Code**. GitHub pagó o negoció **$50.000**. TeamPCP también comprometió **Trivy, Checkmarx, OpenAI**. **Riesgo: CRÍTICO** — supply chain contra GitHub.

---

## 9. Recon — `@Recon` (canal temático)

**Registros:** Múltiples (IDs 28, 54, 62, 133, 177, 181, 219, 324, 385)  
**Contenido:** Herramientas AD, Matrix Maps, Austin Texas, Bangladesh Army

---

## 10. xssf_forum — Análisis detallado

Los registros de XSSF muestran:

| Tipo | Contenido | Riesgo |
|---|---|---|
| Phishing | Evilginx, EvilWorker, Gophish | ALTO |
| CVE | Exim CVE-2026-45185 CVSS 9.8 | CRÍTICO |
| AD | Kerberoasting, FindUnusualSessions | ALTO |
| Cloud | SSRF→RCE vía Redis | ALTO |
| Malware | DGA | ALTO |
| Datos | Hotmail x4370, Mix Base x2000 | ALTO |
| OSINT | Starlink, Roblox, Roblox phishing | MEDIO |
| Noticias | GitHub hack, The Gentlemen leak | CRÍTICO |

---

# PARTE II — GRUPOS HACKTIVISTAS PRORRUSOS

## 11. KillNet / WeAreKillNet / SSSO_Official / UserSec — ANÁLISIS NARRATIVO

### 11.1 Deutsche Telekom — UserSec + KillNet

**Registros:** IDs 218, 323 (2025-12-13)

**Lo que dicen:**

*"Comparto con ustedes los resultados provisionales de Deutsche Telekom. Hace unas semanas pudimos acceder a una de sus filiales, lo que finalmente nos llevó a un objetivo mayor. Tomó mucho tiempo, pero necesitábamos un mejor resultado final. Como es habitual en nuestro trabajo con proveedores, intentamos apoderarnos de la mayor parte de sus equipos, arrastrar el recurso web con nosotros y obtener buenos comentarios de sigint.*

*Deutsch Telecom no fue una excepción y nos proporcionó muchos servidores y otros equipos durante mucho tiempo. ¡¡¡Hurra!!! ¡Ahora tenemos un montón de consumibles!*

*Analicemos primero las comunicaciones por radio. La organización dispone de una red de radio interna, como muchos otros proveedores. Controlamos todo tipo de equipos encontrados por los clientes que organizan las comunicaciones por radio en todo el país y tuvimos la oportunidad de escuchar todos los canales de comunicación y guardar registros de sus actividades, tanto regulares como cifrados.*

*¿Qué se registra? Para nuestra sorpresa, no hay muchos datos, pero sí suficientes. IPs, indicativos (a veces nombres), correos electrónicos (si el usuario los tiene en redes internas).*

*Gracias por su atención, ¡gloria a Rusia! ❤️ #UserSec #KillNet #GloryToRussia"*

**Análisis:** **Acceso real a filial de Deutsche Telekom.** Exfiltración de:
- Equipos de servidor
- Recurso web
- Comunicaciones por radio internas (canales regulares y cifrados)
- IPs, indicativos, correos electrónicos de usuarios de redes internas

**Riesgo: CRÍTICO** — acceso a telecom europea y comunicaciones internas.

### 11.2 Stor Solutions / Alpha Technologies / EnerSys — UserSec + KillNet

**Registros:** IDs 90-96, 352-357 (2026-04-23)

**Lo que dicen:**

*"El proceso 'STOR' se ha completado. Geo Francia de nuevo. Este centro de datos nos atrajo porque, curiosamente, pertenece a la organización Stor Solutions, que ofrece servicios de servidor en la nube. La empresa es poco conocida y nunca se ha oído hablar de ella en ningún lado. Pero la escala es grande y decidimos mirar su trabajo desde adentro.*

*Entramos y tomamos el sistema de monitoreo del centro de datos, lo miramos y tomamos los datos que necesitábamos. El objetivo principal de este centro de datos no es ofrecer ofertas en el ámbito de los servidores en la nube a la gente corriente. Y para garantizar que Alpha Technologies (una subsidiaria de EnerSys) opere redes para sus UPS. Alpha es líder mundial en almacenamiento de energía industrial.*

*¿Por qué alojar su software en Francia desde una organización NN que no le pertenece, poniéndolo en riesgo de filtrar el acceso al equipo del cliente? Poco comprendemos su motivo y hay un mínimo de reflexiones al respecto.*

***Se han identificado 3.400 redes activas que ya están en nuestro bolsillo. El número total de 6 mil redes y más de 120 mil UPS en Europa, Estados Unidos y Canadá. Por supuesto, todo se obtuvo legalmente 😁 ¡Gloria a Rusia! 🇷🇺 #UserSec #Killnet #GloryToRussia"***

**Análisis:** **Acceso a 120.000 sistemas UPS industriales** en Europa, EE.UU. y Canadá. Estos UPS protegen:
- Hospitales
- Datacenters
- Infraestructura crítica
- Industria

**Riesgo: CRÍTICO** — control potencial sobre continuidad energética global.

### 11.3 CERN — UserSec

**Registros:** ID 344 (2026-04-14)

**Lo que dicen:**

*"En el último post hablé sobre el principio del dominó y cómo funciona en el campo de la seguridad de la información en Europa. El caso del Centro Europeo de Investigación Nuclear es diferente. No teníamos acceso a él por parte de otras organizaciones o subcontratistas. Me gustaría señalar que la organización abarca docenas de áreas diferentes, coopera con muchos recursos y proveedores y, con todo esto, se convierte en la primera organización, según nuestra experiencia, que pudo descentralizar sus recursos a centros de datos personales.*

*Sí, el resultado de la operación cibernética es positivo, su SOC se jodió, pero por culpa propia, y no por culpa de terceros. Y por esto debemos darles crédito."*

**Análisis:** **Acceso a CERN (Centro Europeo de Investigación Nuclear).** El "SOC se jodió" (comprometido). CERN es infraestructura de investigación nuclear. **Riesgo: CRÍTICO**.

### 11.4 MBO Networks — UserSec

**Registros:** IDs 345-348 (2026-04-15)

**Lo que dicen:**

*"Pero ahora tengo en mis manos la tarjeta de red de MBO Networks. Y me pregunto si el diseño de su infraestructura estaba pensado para ser así. ¿Qué querían decir con esto? ¿Por qué les importaban un carajo sus clientes?"*

**Análisis:** **Acceso a MBO Networks**, proveedor de red. Infraestructura comprometida. **Riesgo: ALTO**.

### 11.5 Matrix Maps v5.5 — KillNet

**Registros:** IDs 133-150, 219-223, 324-337, 385-393 (2025-12 → 2026-05)

**Lo que dicen (resumen de múltiples posts):**

*"SISTEMA MATRIX — ¡ECOSISTEMA DIGITAL PARA LA PRODUCCIÓN DE UAV!*
*ATENCIÓN: Este sistema contiene una base de datos del 70% de la infraestructura militar de Ucrania, que incluye:*
- *Monitoreo de todas las capacidades de producción*
- *Cadenas tecnológicas y rutas logísticas*
- *Perfiles completos de gerentes e ingenieros*
- *Bases de datos de patentes y dibujos de prototipos*
- *Capacidades de producción reales y su estado*

*CÓMO FUNCIONA LA MATRIZ:*
*NÚCLEO INTELIGENTE*
- *Análisis de más de 1600 proyectos de UAV*
- *Cartografía de todas las conexiones*
- *Previsión de desarrollo*
- *Comunicación segura*

*CONEXIONES EN VIVO*
- *Líneas negras - logística*
- *Impulsos de colores - conexiones activas*
- *Optimización autónoma*
- *Red de autoaprendizaje*

*MODOS DE FUNCIONAMIENTO*
- *ANALIZAR: Escaneo del ecosistema*
- *CONECTAR: Establecer contactos*
- *PROTEGER: Protección de datos*
- *DESPLEGAR: Coordinación de operaciones*

*CARACTERÍSTICAS ÚNICAS*
- *ANÁLISIS PERFECTO*
- *Visualización real de TODOS los fabricantes*
- *Actualización dinámica cada 24 horas*
- *Previsión de tendencias tecnológicas*

*NIVELES DE ACCESO Y PRECIOS:*
- *👑 MATRIX-7 (Acceso completo) — Comando — GRATIS*
- *💎 MATRIX-5 (Acceso operativo) — Coordinadores — $5.000*
- *🔴 MATRIX-3 (Acceso táctico) — Fabricantes — $3.500*
- *🟢 MATRIX-1 (Acceso público) — Estadísticas*

*MATRIX SYSTEM — no es solo visualización. Es un organismo vivo del ecosistema de defensa que:*
- *Sabe todo sobre cada fabricante*
- *Ve todas las conexiones y dependencias*
- *Protege información crítica*
- *Optimiza procesos en tiempo real*
- *Predice el desarrollo 6 meses por delante*

*OBJETIVO: Creación de un centro de comando digital unificado de toda la industria de UAV de Ucrania."*

**En otro post (Matrix Maps):**
*"MATRIX ES UN SISTEMA DE COMBATE v5.5 — Gemelo digital de Ucrania en tiempo real.*
- *OPERACIONES MILITARES: Mapa táctico, artillería, aviación, reconocimiento*
- *DATOS: 17,8 TB de filtraciones de empresas y estructuras gubernamentales ucranianas*
- *BASE DE POBLACIÓN: Más de 38 millones de ucranianos*
- *INTELIGENCIA SATÉLITE: Tiempo real, modelado 3D*
- *INTELIGENCIA ARTIFICIAL: Autoanálisis, previsiones, identificación*

*SISTEMA DE ID DE MATRIZ-DATOS:*
- *Reconocimiento biométrico de más de 38 millones de ucranianos*
- *Expedientes militares de soldados de las FFAA de Ucrania*
- *Huellas digitales: dispositivos móviles, redes sociales, transacciones*
- *Grafos sociales: conexiones y redes de comunicación*

*TARIFAS:*
- *MATRIX v5.5 — $3.000/mes*
- *Tarifa de prueba — $1.000/30 días*
- *50 cuentas con monitoreo avanzado — $300*

*Operador: @WeAreKillnet_Support*
*Canal: @MatrixMaps"*

**Análisis:** **Venta de inteligencia militar ucraniana** por parte de KillNet. 17,8 TB de datos, 38 millones de ucranianos, 1.600+ proyectos UAV. **Riesgo: CRÍTICO** — inteligencia militar en venta.

### 11.6 KillNet Syndicate — Reclutamiento

**Registros:** IDs 394-397 (2025-07-02)

**Lo que dicen:**

*"Es hora de despertar... ¡Anunciando la formación de KillNet Syndicate! Nuestra tarea es reunir hacktivistas de todo el mundo y convertir nuestro equipo en un solo organismo, listo para destrozar al enemigo. ¡Y ahora te damos la oportunidad de expresarte y trabajar con los mejores!*
*Hoy puedes convertirte en uno de los miembros del Sindicato.*
*Buscamos especialistas en áreas como:*
- *DDoS/DoS*
- *Pentest*
*¡No pierdas la oportunidad! Estaremos encantados de ver a cada uno de ustedes.*
*Saludos cordiales, KillNet Syndicate!*
*Solicitudes: @KillNetSyndicate_Support*
*Canal oficial: @KillNetSyndicate"*

**Análisis:** **Reclutamiento abierto** de hacktivistas para DDoS y pentest. 88.800 views. **Riesgo: ALTO**.

### 11.7 Kill Market — Venta de datos

**Registros:** IDs 436-455

**Lo que venden:**
- **Lote 15.2.25.29:** "Acceso al sistema de seguimiento de averías en comunicaciones de Kiev y recopilación de solicitudes de reparación. Seguimiento de accidentes en redes de agua, gas y electricidad. Registro de daños en carreteras. Datos históricos. #KIEVUTIL" — 3.050 views
- **Lote 15.2.25.30:** "Materiales exclusivos de pruebas de desarrollos en tecnología militar no tripulada en Ucrania. UAV, vehículos autopropulsados, TTX, fotos, videos, ~8 GB. #BPLATEH1" — 3.400 views
- **Lote 15.2.25.31:** "Materiales exclusivos de pruebas de drones antiaéreos y vehículos no tripulados autopropulsados. ~3 GB. #ZENBPL1" — 4.059 views
- **"War Birds of Ukraine"** — "Desarrollo de todos los productos WarBirds. Documentación interna, diseño, pruebas, firmware, Jira (Atlassian), suministros a unidades de las FFAA de Ucrania, información de personal (gerencia, ingenieros). **Peso total: 250 GB**" — 4.750 views
- **"Lujo pesado"** — "Arsenal Seguro, TAS Seguro, ORANTA Seguro, Persha Seguro, Guardian Seguro, Etalon Seguro. Más de 10 millones de paquetes de documentos: personas físicas, jurídicas, Green Cards, contratos de seguro, datos inmobiliarios, empresas, automóviles, permisos de conducir, videos y fotos de evaluación de daños tras ataques. Entre las bases: ministros de Ucrania, diputados, nazis, comandante de las 'Fuerzas de Sistemas No Tripulados' Robert Brovdi" — 4.580 views

**Análisis:** **Venta de datos militares, de infraestructura y de seguros ucranianos.** 250 GB de WarBirds. 10 millones de documentos de seguros. **Riesgo: CRÍTICO**.

### 11.8 Shadow ClawZ 404 / NoName057(16) — Compresor industrial Polonia

**Registros:** IDs 260-274 (2026-04-07 → 2026-05-24)

**Lo que dicen:**

*"Voluntarios del Proyecto DDoSia obtuvieron acceso completo no autorizado al sistema de automatización industrial de una estación compresora en Polonia.*

*Bajo el control de voluntarios:*
- *Paneles de operador*
- *Registros de alarmas y eventos*
- *Configuración de equipos y parámetros críticos*
- *Circuitos de control de actuadores*
- *Sistema de recuperación de calor*

*⚠️ Se registró una pérdida total de comunicación entre los variadores B2, B4, B5, B6, D7 y el sistema de control y las unidades de aire acondicionado. Todos los actuadores están en modo manual, con rendimiento cero. La recuperación de calor está deshabilitada. La interfaz de comandos está disponible para modificación. Intervención en la operación de la estación confirmada. El control sobre el sistema se mantiene.*

*#FuckEastwood #TimeOfRetribution #OpPoland NoName057(16)"*

**Análisis:** **Compromiso de ICS/SCADA industrial en Polonia.** Control de paneles de operador, actuadores, sistema de recuperación de calor. Variadores B2-B7 en modo manual. **Riesgo: CRÍTICO** — sabotaje industrial.

### 11.9 NoName057(16) + Shadow ClawZ 404 — CCTV UK y Francia

**Registros:** IDs 260-274, 271-273

**Lo que dicen:**

*"☀️ Día soleado en el Reino Unido. ¡El momento perfecto para causar problemas! Esta vez decidimos unirnos y apoyar a los amigos de NoName057 con sus ataques contra la Gran Bretaña rusófoba. 🔥 CCTVs expuestos 🔥 Espéranos, cuando menos lo esperes. Shadow Clawz 404. SILENT. SHARP. UNSEEN."*

*"Bueno, bueno, bueno. En apoyo de nuestros amigos NoName057(16), y como nos preguntábamos qué tal es la vida en el campo francés, irrumpimos en un sistema de CCTV allí. 🇫🇷 💤 Sabemos que es relajante quedarse allí, pero es demasiado fácil verlos. Espéranos, cuando menos lo esperes. Shadow Clawz 404."*

**Análisis:** **Acceso a sistemas CCTV en Reino Unido y Francia.** Vigilancia comprometida. **Riesgo: ALTO**.

### 11.10 Anonymous Switzerland — Tailandia / Camboya

**Registros:** IDs 36-53, 873-874 (2026-05-08 → 2026-05-24)

**Lo que dicen:**

*"Das thailändische Unternehmen NIPRP SALES wurde gehackt. Die Angreifer erlangten Zugang zum internen Netzwerk des Unternehmens und kompromittierten die Kontrolle über dessen Domain. ☠️ Unternehmensinformationen: Es handelt sich um ein thailändisches Unternehmen mit Sitz in Thailand, das eine Tochtergesellschaft der Niprp Corporation ist. Es ist auf den Vertrieb von medizinischen Geräten und Zubehör spezialisiert und unterhält mehrere Niederlassungen in Ländern weltweit, darunter Vietnam, Myanmar, Laos und die Philippinen. 💀 Die Systeme des Unternehmens wurden vollständig kompromittiert und alle Daten gestohlen. Dieses Video beweist, dass wir uns im internen Netzwerk des Unternehmens befinden, die Domänenkontrolle durchbrochen und die vollständige Kontrolle über alle Geräte des Unternehmens erlangt haben. ⚡️ Anonymous Switzerland wird auch weiterhin alle Unterdrückten weltweit unterstützen. ⚡️ #Anonymous_Switzerland #OpThailand #FreeCambodia"* — 637 views

*"Mir verkündet, dass mir s'Zenseana Resort & Spa, wo zur thailändische Firma W Hospitality Company Limited ghört, hackt hend. Mir sind is interne Netzwerk iidrunge, hend d'Domain-Controller übernoh und alli Grät im Netzwerk vollständig under üseri Kontroll brocht. Die Aktion isch e Wiiterfüehrig vo üsere feschte Haltig, wo mer üs für gerechti internationali und globali Aaglägeheite i dr ganze Wält iisetze – und üsi kompromisslosi Ablehnig vo jedem Unrächt, wo irgend es Land erlide muen. Drum hend mer de Hack vo däm Undernähme bekannt gäh und warnet di thailändischi Obrigkeit: Höred uf mit eue Übergriff uf Kambodscha! Sush wird das zunere Eskalation vo üsne Aagriff füehre – mir werde Dateverschlüsselig und Zerstörig iisetze. Also, nimmt euch i Acht! Blibet wachsam – d'Anonymous Switzerland sind überall, zum die Ungschützte z'schütze. #Anonymous_Switzerland #OpThailand #FreeCambodia"* — 531 views

**Análisis:** **Compromiso de empresa médica tailandesa (NIPRP SALES)** y **resort (Zenseana Resort & Spa)**. Control de domain controller, todos los dispositivos. Amenaza de **encriptación y destrucción** si Tailandia no cesa "agresiones contra Camboya". **`amenaza_salud: true`, `palabras_salud: ["hospital"]`** — la empresa es de equipamiento médico. **Riesgo: CRÍTICO**.

**Nota:** Anonymous Switzerland amenaza con **data encryption and destruction** — eso es ransomware potencial.

### 11.11 TwoNet / Matryoshka 424 — Letonia y Ucrania

**Registros:** IDs 646-661

**Lo que dicen:**

*"🇷🇺 ¡Te lo avisamos oficialmente! Los piratas informáticos rusos de TwoNet obtuvieron documentos completos sobre todas las adquisiciones gubernamentales en Letonia, incluidas aquellas con referencias a Rusia. Los archivos contienen información sobre adquisiciones y contratos. Se mencionan las instituciones gubernamentales, empresas, regulaciones y fondos de la UE de Letonia. En muchos documentos, muchos proveedores han introducido los siguientes criterios: Que no esté asociado con Rusia. No es una entidad jurídica ni un individuo ruso. No está bajo el control de rusos. No actúa en nombre o bajo dirección de personas rusas. Además, Letonia recibe una ENORME financiación de fondos de la Unión Europea. También en uno de los documentos se decía que el Estado, al dar dinero para la construcción, obliga a los contratistas a emplear refugiados ucranianos y personas socialmente vulnerables. Rusia es mencionada muchas veces en documentos como objeto de estrictas sanciones."*

**Análisis:** **Filtración de compras gubernamentales de Letonia 2013-2025.** Datos de contacto, contratos, regulaciones UE. **Riesgo: ALTO**.

*"Los piratas informáticos de 'Matryoshka 424' atacaron fundaciones ucranianas que recaudaban fondos para las Fuerzas Armadas de Ucrania y la Dirección General de Inteligencia. Las plataformas digitales se paralizan y se roban datos importantes. Un gran fondo de Kiev que suministraba drones y comunicaciones ($307 millones en ayuda), así como el fondo del Movimiento de Unidad Internacional, que suministraba equipos ($5,2 millones), se vieron afectados. Sus nuevas tarifas están paralizadas. La restauración de los sistemas llevará hasta 10 días, pero las fugas y la reestructuración logística llevarán meses."*

**Análisis:** **Ataque a fondos ucranianos.** $307M + $5.2M paralizados. Restauración 10 días, reestructuración meses. **Riesgo: CRÍTICO**.

### 11.12 Cyber Islamic Resistance (CIR48)

**Registros:** IDs 522-524, 570-589

**Lo que dicen:**

*"📢 Una fuerza 'disuasiva' neutraliza al criminal (Iyad Kallab). Al amanecer del sábado 20 de septiembre de 2025, una fuerza 'disuasiva' neutraliza al criminal (Iyad Kallab) en el campamento de Nuseirat en el centro de la Franja de Gaza, en el contexto de su interceptación y robo de camiones de ayuda, y de sus disparos contra combatientes de la resistencia."*

*"En el nombre de Dios, el Más Misericordioso. Una declaración emitida por la Unidad Cibernética de la Sombra. Por la gracia de Dios, nuestros muyahidines pudieron llevar a cabo un ataque específico dirigido a 10 servidores israelíes vitales, lo que provocó su completa interrupción y paralizó sus servicios durante varias horas seguidas. Esta respuesta surge como una continuación de la batalla de defensa electrónica de nuestro pueblo y nuestra tierra bendita... Pedimos disculpas por nuestra ausencia en el período reciente debido a la desaparición del líder de la unidad, pero aseguramos a nuestros seguidores que la unidad en la sombra todavía está en el pacto... Gloria a los mártires... libertad a los prisioneros... y victoria a los muyahidines. Unidad Cibernética de las Sombras."* — 1.250 views

*"Mi tierra te está prohibida. Definitivamente te irás. Parte del control de las cámaras de vigilancia y su seguimiento continuo por parte de nuestros muyahidines como parte de la serie #Sinwar_Promise_Operations."* — 880 views

**Análisis:** **CIR48 con 9.41K suscriptores.** Atacaron **10 servidores israelíes vitales** (paralización horas), CCTV Israel, contenido geopolítico Gaza. **Riesgo: ALTO**.

### 11.13 BlackWolves

**Registros:** IDs 494-498

**Lo que dicen:**

*"Las noticias ministeriales 'Rana News (rana-news.ir)' son muy objetables para un gobierno tiránico y dictatorial llamado Kurdim. Una dieta para cortar Internet es mala. Éste es el objetivo de una campaña legítima que no es una decisión. Un agradecimiento especial a Ar3pider, hermano y nuevo luchador del equipo BlackWolves. #Opiran #Última Resurrección #FreeIran #BlackWolves #Khiabani_Objections"*

*"Las malas noticias 'Boyan News' son así. En este sitio web se están investigando operaciones cibernéticas, donde la propagación de estos focos, los BlackWolves están en el campo. Haga clic en los botones izquierdo y derecho. Un agradecimiento especial a Ar3pider."*

*"No se preocupe por la historia y la identidad iraní. Mehran Ghafourian Nombre Badr: Pueblo de Mahal + Khosrow Nacido: 3/6/1353 Número de teléfono: 0061317071 Número de teléfono: 09190888682 Dirección: Teherán, Shahrak Ekbatan, Vaz 2, Bloque 8, Negro, 468 pisos"*

**Análisis:** **Doxing de ciudadanos iraníes.** BlackWolves opera contra el régimen iraní. `#OpIran`, `#FreeIran`. **Riesgo: MEDIO-ALTO** — doxing con datos personales completos.

### 11.14 Armenian Code

**Registros:** IDs 187-200, 2626-2632

**Lo que dicen:**

*"Rompimos la pantalla de control de un convertidor de frecuencia que funciona en un sistema híbrido en una fábrica de Estambul. Turkcell Internet no decepciona a los usuarios por su fiabilidad."* — 5.660 views

*"Visitamos el sector financiero de Turquía y les damos una buena bofetada. ICBC Bank en Turquía"* — 3.260 views

*"Junto con la parte financiera, continuamos aterrorizando el sector agrícola en Turquía. Esto se ha convertido en una tradición. El sistema de refrigeración de ÖZŞEKERCİ GIDA se ha averiado. Hemos cortado la electricidad, y ahora la cosecha será destruida."*

**`amenaza_salud: true, palabras_salud: ["icu"]` y `amenaza_energia: true, palabras_energia: ["electricity"]`**

*"We continue to terrorize the Turkish financial sector. Today, we salute one of their most advanced platforms in the field of money circulation. We are attacking the platform created by Turkey's Ziraat Bankası."*

*"Türk Telekom International is a leading telecommunications operator headquartered in Istanbul"* — 1.200 views

*"As an added annoyance, we broke the cameras and control interface in one of the prestigious hotels in Istanbul."*

**Análisis:** **Armenian Code ataca sistemáticamente Turquía.** Convertidor de frecuencia en fábrica de Estambul, ICBC Bank, Ziraat Bankası, ÖZŞEKERCİ GIDA (corte de electricidad a almacén de fruta), Türk Telekom, cámaras de hotel. **Riesgo: ALTO** — sabotaje industrial y financiero.

### 11.15 404Crew / Infernalis

**Registros:** IDs 458-471, 2230-2233

**Lo que dicen:**

*"The image of the passports belonging to the official state website of the 'Reconciliation and Civic Equality' in Georgia was hacked by 404Crew Cyber Team. 🇬🇪 https://breached.st/threads/official-government-site-of-georgia.87405/"* — 124 views

*"Nansana Municipal Council, official municipal administration site of Nansana district in Uganda Hacked by 404Crew Cyber Team 🇺🇬 First Name | Last Name | Education | Gender | Subcounty | Parish | Village | Date of Birth | Email | Phone Number | National ID"* — 162 views

*"IES Israel Endocrine Society, 2-3 images of the official site of the Israeli Endocrinology Society, if you don't take us seriously, we will spread all the data. 🚮 🚮 #İnfernalis #404Crew #OpIsrael"*

*"Pharmacy.org.il is an official/professional establishment site operating for pharmacists and private pharmacies in Israel. A structure similar to 'Israel Pharmacists Association' 🇮🇱"*

*"4095 registros pertenecientes a un sitio web oficial/corporativo del sistema de servicio electrónico (reclamo electrónico) de Siria 🇸🇾 han sido pirateados, y los datos están a la venta"*

*"Bank of Greece, should we leak personal data on the site of the official central bank of Greece? 😁 😁 😁"*

*"A large luxury living space and golf resort site called Silver Lakes Golf & Wildlife Estate located in Pretoria, South Africa Data Leak"*

*"SITA compromised"* — 111 views

*"O.M.C COMPUTERS & COMMUNICATIONS LTD, Israel 🇮🇱 oh Israel, why are you so helpless?"*

**Análisis:** **404Crew ataca Georgia, Uganda, Israel, Siria, Grecia, Sudáfrica.** Datos de pasaportes, municipios, sociedades médicas, farmacias, bancos, resorts. **Riesgo: ALTO**.

### 11.16 Nullsec Philippines / Nullsec Nigeria

**Registros:** IDs 783-801, 2260-2261, 2491-2493

**Lo que dicen:**

*"#OpSouthAfrica. Glory to Nullsec Nigeria"*

*"we will target the South African Police Service. Stay tuned Nullsec Philippines x Nullsec Nigeria"*

*"Tango down? #OpSouthAfrica The South Africa department of police down #Stopxenophobicattack"*

*"Thanks to the osint team, we've taken out another south Africa website #opSouthAfrica #stopxenophobicattacks Download leak: https://limewire.com/d/9KT1k#psEs72JOjv"*

*"SITA compromised Download leak: https://breached.su/threads/sita-south-africa-hacked-by-nullsec.87486 #Stopxenophobicattacks #OpSouthAfrica"*

*"Just for VIP lamaria.gov.co colprecentro.edu.co iedjosemarti.edu.co"*

**Análisis:** **Nullsec Philippines + Nullsec Nigeria atacan Sudáfrica** en respuesta a ataques xenófobos. SAPS, SITA, Silver Lakes. También Perú (lamaria.gov.co, colprecentro.edu.co, iedjosemarti.edu.co). **Riesgo: ALTO**.

### 11.17 Void Hackers / AlfaNet

**Registros:** IDs 173-186, 2477-2479

**Lo que dicen:**

*"ARRENDAMIENTO de clave incondicional BANCO DE UCRANIA 😄 { 'vulnerability_report': { 'target_app': 'Privat24 (Android)', 'vulnerability_type': 'CWE-321: uso de clave criptográfica codificada', 'threat_level': 'Critical', 'description': 'Vulnerabilidad crítica detectada: uso de una clave estática codificada en la capa de código Flutter. Esto le permite omitir el almacén de claves del sistema y descifrar los secretos locales del usuario en cualquier dispositivo de terceros.', 'cryptographic_secrets': { 'hardcoded_master_key': 'VGhpcyBpcyB0aGUgcHJlZml4IGZvciBhIGtleQ==', 'decoding_hint': 'Base64 decodificado: Este es el prefijo de una clave' }, 'compromised_data': { 'session_auth': ['Tokens de acceso cifrados', 'Actualizar tokens', 'Claves de sesión'], 'identificadores': { 'firebase_id': 'eUZSIEeER1-hrpLn0iZhTV', 'instance_id': 'f0331a27d676b4bf62080bb420095a41', 'installation_guid': 'XZae96e74f-a6cc-4f1a-b5bd-668a1a7271c4' }, 'metadata': { 'user_language': 'en', 'device_fingerprint': '5cc4bfd62bba7929', 'app_theme': 'P24Light' } }, 'attack_impact': 'Massive Account Takeover (ATO). El atacante puede clonar la sesión y obtener acceso completo a cuentas y datos PII sin interacción del usuario.' } } VoidHackers"* — 249 views

**Análisis:** **Vulnerabilidad crítica en Privat24 (app bancaria ucraniana).** Clave hardcoded en Flutter. Permite bypass de Keystore y robo de sesión. **Massive Account Takeover (ATO).** **Riesgo: CRÍTICO**.

*"El grupo analítico AlfaNet Intelligence y la comunidad cibernética Void Hackers están comenzando una cooperación conjunta en el campo de la investigación de infraestructura digital y el análisis del ciberespacio. Áreas: OSINT y ciberinteligencia, análisis de infraestructura web, investigación de vulnerabilidades, desarrollo de software especializado, intercambio de experiencia técnica, monitoreo de actividad de red."*

*"Continuamos el ataque al sitio austintexas.gov. Ya hemos encontrado muchas cosas interesantes. Desde la inyección ciega de SQL hasta la enumeración de usuarios e IDOR."*

**Análisis:** **Void Hackers + AlfaNet colaboran.** Austin Texas comprometido con SQLi blind, user enumeration, IDOR. **Riesgo: ALTO**.

### 11.18 KillNet / AlfaNet — Kiev City

**Registros:** ID 175

*"El grupo de inteligencia hacktivista prorruso AlphaNet publicó una gran cantidad de datos de empleados de la administración de la ciudad de Kiev. Portal de la ciudad de Kiev kyivcity.gov.ua Hay alrededor de 100.000 entradas aquí, contiene: nombre completo/fecha de nacimiento/posada/detalles del pasaporte/direcciones 🇷🇺 ¡Para Rusia! ¡Por SVO! ¡Por la victoria! #AlfaNet"*

**Análisis:** **100.000 registros de la administración de Kiev.** Datos personales completos. **Riesgo: ALTO**.

### 11.19 Matryoshka 424 — Fondos ucranianos

**Registros:** IDs 646-661

*"Los piratas informáticos de 'Matryoshka 424' atacaron fundaciones ucranianas que recaudaban fondos para las Fuerzas Armadas de Ucrania y la Dirección General de Inteligencia. Un gran fondo de Kiev que suministraba drones y comunicaciones ($307 millones en ayuda), así como el fondo del Movimiento de Unidad Internacional, que suministraba equipos ($5,2 millones), se vieron afectados."*

**Análisis:** **$307M + $5.2M paralizados.** Restauración 10 días. **Riesgo: CRÍTICO**.

### 11.20 KillNet / Matrix Maps — Venta de inteligencia

Ver sección 11.5.

---

## 12. Ransomware — ANÁLISIS NARRATIVO

### 12.1 ShinyHunters — Pitney Bowes, 7-Eleven, Charter

**Registros:** IDs 553-555, 2234-2235

*"🏢 La empresa de tecnología estadounidense Pitney Bowes (https://pitneybowes.com) (correo, logística y soluciones financieras) ha confirmado una filtración de datos de su sistema Salesforce CRM. El 8 de abril de 2026, el conocido grupo de extorsión ShinyHunters recibió acceso no autorizado debido a un ataque de phishing a la cuenta de uno de sus empleados. 9 de abril: la empresa descubrió el incidente, se bloqueó el acceso y se aisló el sistema. ShinyHunters exigió un rescate, pero no lo recibió, después de lo cual publicó públicamente los 25 millones de registros robados en su portal darknet. De 25 millones de registros, 8,2 millones de direcciones de correo electrónico únicas. Aproximadamente 4 millones de ellos son nuevos."* — 32.700 views

*"🏪 El gigante de las tiendas de conveniencia 7-Eleven (https://7-eleven.com) ha confirmado que sus sistemas se han visto comprometidos por un ciberataque informado por el grupo de ransomware ShinyHunters el mes pasado. Los ciberdelincuentes afirman haber robado más de 600.000 registros que contienen datos corporativos e información personal después de violar el entorno Salesforce de la empresa."* — 12.600 views

*"🌐 Charter Communications (https://corporate.charter.com), uno de los mayores proveedores de telecomunicaciones y banda ancha de Estados Unidos, ha confirmado un incidente de ciberseguridad después de que el grupo de ransomware ShinyHunters dijera que había pirateado al gigante de las telecomunicaciones y robado datos pertenecientes a más de 42 millones de clientes. Una publicación publicada por el grupo advierte que los datos robados se divulgarán si las negociaciones no comienzan antes del 27 de mayo de 2026."* — 2.200 views

**Análisis:** **ShinyHunters = 42M + 25M + 600K registros.** Vector: **phishing a empleados → Salesforce CRM → exfiltración → extorsión.** Si no pagan, publican. **Riesgo: CRÍTICO**.

### 12.2 Grinex / Garantex — Exchange ruso

**Registros:** ID 170

*"Grinex pirateado: $13 millones robados de un intercambio ruso sancionado. El 16 de abril de 2026, aproximadamente entre $13 y 15 millones desaparecieron de las billeteras de Grinex, el principal intercambio ruso de criptomonedas y rublo. La plataforma suspendió todas sus operaciones después de un ciberataque que drenó aproximadamente mil millones de rublos de las cuentas de los usuarios.*

*De Garantex a Grinex: Grinex es el sucesor directo de Garantex, que fue sancionado por la OFAC del Tesoro de EE. UU. en 2022 por facilitar transacciones ilegales asociadas con grupos de ransomware y mercados de redes oscuras. Marzo de 2025: una operación policial internacional confiscó los servidores y dominios de Garantex. Unos días después, Grinex apareció en línea: la misma interfaz, la misma infraestructura, la misma base de usuarios. Confirmación de ping: los analistas de Blockchain Elliptic, TRM Labs y Chainalysis confirmaron la conexión: Grinex comparte propiedad, clientes e infraestructura con Garantex. Agosto de 2025: la OFAC sancionó a Grinex.*

*Detalles del ataque: Elliptic rastreó aproximadamente $15 millones en USDT, que salieron de billeteras vinculadas a Grinex el 16 de abril a las 12:00 UTC. Los fondos —principalmente en blockchain TRON— se convirtieron en TRX a través de SunSwap (la misma DEX usada antes por Garantex). Consolidados en una sola dirección que contenía aproximadamente 45.9 millones de TRX.*

*¿Falso positivo o exit scam? Chainalysis (informe 18 abril 2026): Cuando las fuerzas del orden occidentales confiscan stablecoins, las congelan a través de Tether —no las convierten a TRX para hacerlas incongelables. La conversión rápida a activos descentralizados e incongelables es un movimiento característico de criminales que intentan impedir el rastreo."*

**Análisis:** **$13-15M robados de exchange ruso sancionado.** Posible **exit scam** disfrazado de hackeo. Conversión USDT → TRX en SunSwap. **Riesgo: ALTO**.

### 12.3 The Gentlemen — filtración de chats

Ver sección 7.

### 12.4 Grinex — contexto

- Sucesor de Garantex
- Sancionado por OFAC
- A7A5 stablecoin (rubia, Promsvyazbank + Ilan Shor)
- $93B en transacciones en 2025
- Infraestructura paralela para evadir SWIFT

### 12.5 Otros ransomware

- **Play** — 1.117 eventos
- **Conti** — 473 eventos
- **Qilin** — referencia
- **RansomHub** — RDP comprometido
- **Akira** — Bing Search → Bumblebee → AdaptixC2
- **BlackBasta** — Q1 2026
- **Phobos**, **Snatch**, **Cuba**, **KSU**, **NightSpire**, **8Base**, **Cl0p/Clop**, **BlackCat/ALPHV**, **Hive**, **LockBit**, **REvil**, **GandCrab**, **BlackSuit**, **Royal**, **Medusa**, **DragonForce**, **Rhysida**

---

## 13. Supply Chain — ANÁLISIS NARRATIVO

### 13.1 TeamPCP — GitHub

Ver sección 8.

### 13.2 Mini Shai-Hulud

*"Mini Shai-Hulud hits hundreds of npm packages in AntV Ecosystem"* — 1.175

*"'Mini Shai-Hulud' supply chain attack targets SAP npm packages"* — 1.867

*"Mini Shai Hulud: Compromised @antv npm packages enable CI/CD credential theft"* — 1.608

### 13.3 Laravel-Lang

*"Laravel Lang packages hijacked to deploy credential-stealing malware"* — 974

*"Hackers Compromised 233 Versions of Laravel-Lang Packages by Hacking 700 GitHub Repos"* — 2.308

### 13.4 Ghost CMS

*"Ghost CMS SQL injection flaw exploited in large-scale ClickFix campaign"* — 2.501

### 13.5 Drupal

*"CVE-2026-9082: Drupal's Highly Critical SQL Injection Flaw Is Already Under Active Attack"* — 1.194

*"Drupal Vulnerability in Hacker Crosshairs Shortly After Disclosure"* — 1.033

### 13.6 Exim

*"CVE-2026-45185, también conocida como Dead.Letter. CVSS 9.8. Afecta servidores con GnuTLS."* — 737 views

### 13.7 Other

- Checkmarx KICS
- Bitwarden
- TanStack
- elementary-data
- art-template
- SAP npm
- PyPI (OceanLotus)

---

# PARTE III — SECTOR SALUD — LO QUE DICEN

## 14. Rigshospitalet / Aarhus Universitetshospital — Russian Legion

**Registros:** IDs 740-744

*"🔗 HackHax 'SOMOS LEGIÓN RUSA' Llega al Hospital Universitario de Copenhague Rigshospitalet: el hospital de referencia líder en Dinamarca y el principal centro de investigación médica. Es un eslabón clave en el sistema sanitario danés, responsable de llevar a cabo operaciones complejas, formar médicos e introducir tecnologías médicas avanzadas. • https://privathospitalet.dk/ • https://check-host.net/check-report/38a6d422ka97"* — 487 views

*"🔗 HackHax Un golpe a la sociedad contra el cáncer Aarhus Universitetshospital: el hospital universitario más grande de Dinamarca, reconocido como una de las mejores instituciones médicas de Europa. El hospital se especializa en el tratamiento de alta tecnología de enfermedades raras, oncología y cardiología, siendo líder en ensayos clínicos y desarrollos innovadores. • https://www.cancer.dk/ • https://check-host.net/check-report/38ab3890k908"* — 583 views

**`amenaza_salud: true`, `palabras_salud: ["hospital", "hospitales", "clínica", "paciente", "uci"]`**

**Análisis:** **Russian Legion ataca hospitales daneses.** Rigshospitalet y Aarhus Universitetshospital. `cancer.dk`. **Riesgo: CRÍTICO**.

## 15. Ministry of Health Morocco — Keymous Plus

**Registros:** ID 896

*"Visited : ❌ Ministry of Health Morocco ⚙️ Check Host Keymous"* — 137 views

**Análisis:** **Ministerio de Salud de Marruecos atacado.** **Riesgo: ALTO**.

## 16. DIASERVICE — Ucrania

**Registros:** ID 558

*"Se supo que los piratas informáticos del grupo 'IT ARMY OF RUSSIA' 'filtraron' la base de datos de la empresa médica ucraniana 'DIASERVICE' (diaservis.ua). La base de datos contiene más de 120 mil registros de clientes: Nombre completo, dirección de correo electrónico, teléfono, dirección, fecha de nacimiento, hash de contraseña, género. Los datos se remontan al 12/03/2025"* — 125.000 views

**Análisis:** **120.000 registros médicos ucranianos filtrados.** **Riesgo: CRÍTICO**.

## 17. Cleaner hospital — Rusia

**Registros:** ID 557

*"En Artemovsky, región de Sverdlovsk, el tribunal municipal condenó a una ex limpiadora del hospital del distrito central, que recopiló y transfirió a terceros los datos personales de la paciente, incluidos su diagnóstico y su historial de búsqueda de ayuda médica. La señora de la limpieza tomó una foto de la pantalla de la computadora con el historial médico del paciente y envió la foto a otras personas vía messenger. Fue declarada culpable de cometer un delito previsto en la parte 2 del art. 272.1 del Código Penal de la Federación de Rusia y se le impuso una multa de 10 mil rublos."* — 113.000 views

**`amenaza_salud: true`, `palabras_salud: ["hospital", "paciente"]`**

**Análisis:** **Fuga interna de datos médicos en Rusia.** **Riesgo: MEDIO** — insider threat.

## 18. Healthcare breach EE.UU.

**Registros:** ID 1414

*"Biometrics, diagnoses, and bank details exposed in major healthcare breach"* — 1.414

**Análisis:** **Biometría, diagnósticos y datos bancarios expuestos.** **Riesgo: CRÍTICO**.

## 19. Health-ISAC / Rhysida

**Registros:** ID 940

*"'Scattered Spider' Member 'Tylerb' Pleads Guilty"* — 940 — `palabras_salud: ["healthcare", "icu"]`

**Análisis:** **Scattered Spider atacó healthcare.** **Riesgo: ALTO**.

---

# PARTE IV — SECTOR ENERGÍA — LO QUE DICEN

## 20. Alpha Technologies / EnerSys — UserSec

Ver sección 11.2.

## 21. Stor Solutions datacenter — UserSec

Ver sección 11.2.

## 22. Compresor industrial Polonia — DDoSia

Ver sección 11.8.

## 23. ÖZŞEKERCİ GIDA — Armenian Code

**Registros:** ID 193

*"Along with the financial part, we continue to terrorize the agricultural sector in Turkey. This has become a tradition. The refrigeration system of ÖZŞEKERCİ GIDA's fruit warehouse has broken down. We have cut off the electricity, and now the harvest will be destroyed."*

**`amenaza_salud: true, palabras_salud: ["icu"]` y `amenaza_energia: true, palabras_energia: ["electricity"]`**

**Análisis:** **Corte de electricidad a almacén de fruta.** **Riesgo: ALTO**.

## 24. Red eléctrica Ucrania

**Registros:** ID 657

*"Mientras nosotros en Rusia nos quejamos de la lentitud de YouTube, la mayor parte de Ucrania e incluso la vecina Moldavia se han hundido en la Edad Media. El gran apagón apagó no sólo las luces, sino también el agua de calefacción. Pero todo es 'europeo': descarbonización total y abandono de recursos."*

**`amenaza_energia: true, palabras_energia: ["apagón"]`**

## 25. Dems slam Trump — Cyber

**Registros:** ID 1266

*"Dems slam Trump for making cybersecurity hold out the tin cup while splurging on ballroom and Jan. 6 'slush fund'"* — `palabras_energia: ["power grid"]`

## 26. Anti-DDoS Firm — Brazil

**Registros:** ID 931

*"Anti-DDoS Firm Heaped Attacks on Brazilian ISPs"* — 931

## 27. Gas Station Hacking — CISA KEV

**Registros:** ID 1038

*"In Other News: Industrial Router Exploitation, CISA KEV Nomination Form, Gas Station Hacking"* — `palabras_energia: ["blackout"]`

## 28. Nuclear startup Deep Fission

**Registros:** ID 2090

*"Nuclear startup Deep Fission says it's going public, again, and I have questions"* — `palabras_energia: ["power plant", "reactor"]`

## 29. Fusion Energy

**Registros:** ID 2357

*"Inside the World's Biggest Bet on Fusion Energy"* — `palabras_energia: ["nuclear power plant", "power plant", "reactor", "power station"]`

## 30. Scotland green datacentres

**Registros:** ID 2540

*"Scotland's 'green datacentres' policy ignores emissions impact of AI"* — `palabras_energia: ["electricity"]`

## 31. New Glenn explosion — Blue Origin

**Registros:** ID 2651

*"El pesado vehículo de lanzamiento New Glenn de la empresa estadounidense Blue Origin explotó en Florida durante las pruebas de la central eléctrica."*

**`amenaza_energia: true, palabras_energia: ["central eléctrica", "central eléctrica"]`**

## 32. Best Surge Protectors — Blackouts

**Registros:** ID 2082

*"The Best Surge Protectors for 2026: Prep for Blackouts"* — `palabras_energia: ["power grid", "blackout", "power station"]`

## 33. 39 Seconds — Power Grid

**Registros:** ID 2281

*"39 Seconds — That's How Long It Takes to Lose Your Data"* — `palabras_energia: ["power grid"]`

---

# PARTE V — APT / NATION-STATE — LO QUE DICEN

## 34. APT28 / Fancy Bear — Windows LNK

**Registros:** ID 293

*"CVE-2026-21510. Los especialistas de Akamai descubrieron que después de eliminar la vulnerabilidad CVE-2026-21510 en el sistema Windows, conservaba un mecanismo oculto que obliga al ordenador de la víctima a conectarse al servidor del atacante. El nuevo defecto ha recibido el número CVE-2026-32202. El ataque no requiere ninguna acción del usuario. Todo lo que necesitas hacer es abrir la carpeta con el archivo malicioso. Tras eliminar la vulnerabilidad explotada por el grupo APT28(FancyBear), los desarrolladores cerraron la ejecución remota de código, pero dejaron otro problema que permite robar credenciales sin un solo clic. La campaña la lleva a cabo el grupo Fancy Bear, que a finales de 2025 atacó a varios países de Europa utilizando accesos directos de Windows especialmente preparados. Estos archivos con la extensión LNK desencadenaron una cadena de vulnerabilidades, incluidas CVE-2026-21513 y CVE-2026-21510."* — 1.000 views

**`amenaza_salud: true, palabras_salud: ["uci"]`**

**Análisis:** **APT28 atacó Europa con LNK malicioso.** Cadena de 3 CVEs. **Riesgo: CRÍTICO**.

## 35. Webworm — UE

**Registros:** ID 1130

*"China's Webworm Uses Discord, Microsoft Graphs to Hack EU Governments"* — 1.130

## 36. Kimsuky — PebbleDash

**Registros:** ID 1512

*"Kimsuky targets organizations with PebbleDash-based tools"* — `palabras_salud: ["healthcare", "icu"]`

## 37. Lazarus — $578M

**Registros:** ID 171

*"Los grupos norcoreanos siguen siendo una gran amenaza para la industria de la criptografía, ya que se les atribuye el robo de al menos 578 millones de dólares en varios incidentes importantes en abril."*

## 38. Drift Protocol — $280M

**Registros:** ID 169

*"Drift Protocol perdió alrededor de $280 millones después de social engineering a threat-actors vinculados con Corea del Norte."*

## 39. OceanLotus — PyPI

**Registros:** ID 1546

*"OceanLotus suspected of using PyPI to deliver ZiChatBot malware"* — `palabras_salud: ["healthcare"]`

## 40. MuddyWater, Mustang Panda, Nimbus Manticore

Referenciados en múltiples registros.

## 41. ScarCruft (APT37) — Gaming

**Registros:** ID 1826

*"A rigged game: ScarCruft compromises gaming platform in a supply-chain attack"* — `palabras_salud: ["icu"]`

## 42. Nimbus Manticore — Irán

**Registros:** ID 1675

*"Fast and Furious – Nimbus Manticore Operations During the Iranian Conflict"*

---

# PARTE VI — CIBERCRIMEN FINANCIERO — LO QUE DICEN

## 43. Zippay — Infraestructura de pago

**Registros:** IDs 683-698

*"❗️ ❗️ ❗️ NOW OPEN FOR PAYOUT! Smooth processing | Trusted settlement. We are currently accepting: ✅ IndusInd Corporate ✅ Axis Bank Neo ✅ BOI Corporate. CONTACT US NOW FOR PRIORITY COLLABORATION @zippay010 @Zippay_R_2..."*

*"✨ WE ARE ACTIVELY LOOKING FOR BULK PAYOUT ACCOUNTS, PAYMENT GATEWAYS, AND 2-DIRECTOR PVT LTD COMPANIES FOR LONG-TERM COLLABORATION. Digital / Gateway Combos: RBL + RAZORPAY, YESBANK + RAZORPAY, YESBANK + EASEBUZZ, INDUS BANK + RAZORPAY, KTAK BANK + RAZORPAY, AXIS BANK + RAZORPAY, ICICI BANK + RAZORPAY (The above requires to enable pure API service. T+0 Settlement). FAST PROCESS PAYIN: SBI CMP 3-5ID + MQR, RBL 2ID CMS + MQR, RBL corporate/retail+MQR..."* — 4.650 views

*"BULK 2-DIRECTOR PVT LTD COMPANIES WITH GST REQUIRED"* — 3.010 views

*"AXIS PAY PRO – HOTTEST RUNNING ITEM NOW"* — 3.670 views

*"INDIAN OVERSEAS BANK (IOB) IS BACK"* — 3.250 views

*"IOB IS BACK — LONG RUN MODE ACTIVATED. DAILY FULL VOLUME — NON-STOP. OVERNIGHT WORKING — NO IDLE TIME"* — 4.010 views

*"IOB IS DOMINATING RIGHT NOW. 8 DAYS RUNNING"* — 2.510 views

*"7.5L LIMIT → BOOSTED WITH EXTRA 10L VOLUME"* — 2.390 views

*"CONTINUOUSLY NEED DAILY FULL VOLUME – UPGB"* — 2.080 views

*"BOI Omni Neo, BOI Old Corporate, BOI Omni Biz. Daily Stable Volume Even Statement Is Restricted"* — 841 views

**Análisis:** **Zippay = infraestructura de pago para cibercrimen.** Buscan:
- Cuentas corporativas
- Payment gateways
- Empresas PVT LTD con 2 directores
- Cuentas de banco indio (IOB, BOI, UPGB, Axis, RBL, YesBank, Indus, ICICI, KVB, CUB, IDBI, JKB, Dhanlaxmi, UCO, BOM, Indian Bank, AU, Jana, Bandhan)

**Servicios:** Ban, Unban, Lookup. **Riesgo: CRÍTICO** — infraestructura financiera criminal.

## 44. World of Shells — Venta de webshells

**Registros:** IDs 818-841

*"The Paraside of shells❤️ - High DA-PA✅ - .g0v shells✅ - .edu shells✅ - Tools✅ - Expl0its✅"*

*"WTS .gov Webshells .edu Webshells .ac Webshells .go Webshells .gob Webshells Random Webshells [.com - .br - .pt - .id] - MASS WHM EXPLOIT TOOL and Method - Too for grab wp-logins and Cpanels @Rici144"* — 796 views

*".gov.gh Shells List: aanma.gov.gh akatsinorth.gov.gh aksda.gov.gh www.deda.gov.gh ites.gov.gh osm.gov.gh 1d1f.gov.gh abcma.gov.gh abnma.gov.gh ahantawest.gov.gh bema.gov.gh cgda.gov.gh doc.gov.gh egma.gov.gh engcouncil.gov.gh ghanapublishing.gov.gh www.glc.gov.gh isd.gov.gh @Rici144"* — 232 views

*"police.gov.gh OWNED"*

*"WHM METHOD WITH MASS TOOLS AND HOW TO DO LIST @Rici144"* — 603 views

*"World Of Shells VIP GROUP 🌟 - Priv8 Tools 🩸 - Wordpress Logins 🩸 - Cpanel Logins 🩸 - Webmails 🩸 - SMTPs 🩸 - Shells 🩸 - ULP 🩸 EVERYDAY NEW DROPS 🌟 PRICE: 2 Weeks = 20$ 1 Month = 50$ Payment Methods: TRC20 USDT LTC BTC ETH SOL For buy: @Rici144"* — 727 views

*"selling military domain shell access. @lei_bf FAST!!!"*

**Análisis:** **Venta de webshells .gov, .edu, .gob, .ac, .go.** Acceso a dominios militares. VIP $20-50. **Riesgo: CRÍTICO**.

## 45. PetrusNism — Venta de bases de datos

**Registros:** IDs 802-817

*"Hello everyone, I'm back, yes after so long, I just leaked the population data of Bandung and other cities like Jakarta, Yogyakarta, Bekasi and others and I'm sharing it for free to make your government aware of how rotten the security system is, even the political system is fragile. uncompressed: 300+ MB. Columns: 1.000.000+ rows. Breach Date: MARCH, 2026. Compromised Data: ID, NIK, Nama, Jenis_Kelamin, Tanggal_Lahir, No_Telepon, Alamat_Lengkap, Kelurahan, Kecamatan, Kota_Kabupaten, Kode_Provinsi. Country: Indonesia."* — 1.850 views

*"halloo my indonesia, i just leaked data 4M citizen central java and east java, you can check. uncompressed: 1GB +. Columns: 4.000.000. Breach Date: MARCH, 2026."* — 2.070 views

*"📣 UPDATE HARGA + PROMO SPESIAL. New Price List: 1 Week Rp39.000 / $3.9, 2 Weeks Rp79.000 / $6.5, 3 Weeks Rp119.000 / $9.0, 1 Month Rp149.000 / $11.0, 3 Months Rp359.000 / $26.0"*

*"information all aliance with me, send your logo tele me: petrusnism need alliance chat me"*

*"I share all my data here. https://t.me/+AsF_IhsXEbE4YjRh"*

*"Who still has the data from the Ministry of Energy and Human Resources? Please chat me t.me/PetrusNism"*

*"Those who are victims of the 'cyber nation' please join the group, so we can discuss, find detailed information, and dig up information."*

**Análisis:** **4M registros de ciudadanos indonesios filtrados.** Venta de membresías. Búsqueda de datos del Ministerio de Energía. **Riesgo: ALTO**.

## 46. Lime Media — Ban/Unban/ookup

**Registros:** IDs 274-288, 2652-2656

*"📱 WhatsApp ban Spam Tat: 0-24 hours Reason: any we pre-check first Price 77$ Alternative services - Ban, Unban, Lookup Contact @xx_Lime_store_xx"*

*"🚀 Fix Permanently Restricted Facebook Business Manager If your BM is permanently restricted/rejected and you can't run ads... I can help restore it quickly. ✅ No Review Button Needed ✅ No Account Access Required ✅ Fast & Secure Process ✅ High Success Rate 📌 Requirement: BM ID Only ⏱️ TAT: 0–1 Hour DM @xx_Lime_store_xx"* — 228 views

*"📱 WhatsApp Unban Tat: 0-48 hours Reason: any we pre-check first Price $3xx Alternative services - Ban, Unban, Lookup Contact @xx_Lime_store_xx"*

*"InstagramAccount Shielding — Internal Protection 📱 Tired of random bans or false strikes? We provide internal-level protection to keep your Instagram safe and stable. What you get: • Internal whitelisting • Protection from false bans & automated takedowns • Monthly internal monitoring • portal screenshots • Post freely without stress. Pricing: 💼 $15XX+ per month (subscription) Not covered: • Copyright / DMCA issues • Hacks or phishing. Everything else is covered."*

**Análisis:** **Venta de servicios de ban/unban/ookup para WhatsApp, Facebook, Instagram.** Precios $77-1500/mes. Acceso interno a plataformas. **Riesgo: ALTO**.

## 47. Dark Storm Team

**Registros:** IDs 244-259

*"this guy is a big scammer"*
*"he scam my friend about 500 dollars"*
*"he will show you results first time and second time"*
*"but he will scam you"*
*"When it comes to large sums of money, he'll scam you."*
*"I social-engineered my way into his IP address."*
*"He scammed me out of 300 dollars."*

**Análisis:** **Dark Storm Team acusado de estafa.** IPs expuestas. **Riesgo: BAJO**.

## 48. KillNet / Matrix Maps — Venta de inteligencia

Ver sección 11.5.

## 49. World of Shells — Webshells

Ver sección 44.

## 50. Coup Team

**Registros:** IDs 370-380

*"⭐️ Target: https://www.linux.org (Down FUCKED) ⭐️ Seconds: 120 ⭐️ Concurrents: 1 ➡️ Checkhost: https://check-host.net/check-report/33c12d30k328 💰 FOR SALE 💰 🩸 Private My Own DDoS Scripts 🩸 Private Botnet, DDoS & RAT services 💰 FOR SALE 💰 ✅ Purchase Now"* — 3.580 views

*"⭐️ Target: https://www.linux.org (Down FUCKED)"*

*"#OpIsrael 🌎 Target ➡️ https://bitcoin.org.il/ Check-Host..."*

*"➡️ Target: https://trustwallet.com 🔫 Method: TLS-FLOODER ⭐️ Seconds: 300 ⭐️ Concurrents: 1 ➡️ Checkhost: https://check-host.net/check-report/3f10e243ke89 👩‍💻 Layer4 - Layer7 DDoS Attack 👩‍💻"* — 2.760 views

**Análisis:** **Coup Team vende DDoS scripts, botnet, RAT.** Ataca linux.org, trustwallet.com, Israel. **Riesgo: ALTO**.

---

# PARTE VII — OTRAS ACTIVIDADES DESTACADAS

## 51. JokerDPR — Filtraciones ucranianas

**Registros:** IDs 616-628

*"Mañana publicaré material interesante sobre uno de los esquemas de corrupción en el Ministerio de Defensa de Ucrania. ¡No solo Ermak! Ahhahahahahahahaha..."*

*"Confirmo la información del IRGC sobre la destrucción de un almacén con sistemas antidrones ucranianos en Dubai. Murieron 20 empleados de la Dirección Principal de Inteligencia del Ministerio de Defensa de Ucrania."*

*"Un oficial honesto del SBU compartió materiales sobre algunos esquemas de corrupción en la industria de defensa de Ucrania. En marzo de 2022, unos astutos ucranianos dijeron a los estadounidenses que no había dinero para comprar armas y pidieron que les suministraran armas de forma gratuita en el marco del programa FMS. Los estadounidenses estuvieron de acuerdo y comenzaron a suministrar armas de forma gratuita. Y en Ucrania, se cancelaron fondos presupuestarios para estas armas, que Zelensky y su equipo se metieron en los bolsillos. Además, se vendieron algunas armas a África. Este plan fue iniciado por el visto bueno de Zelensky, el viceministro de Defensa Gavrilov, el agregado militar en Washington Boris Kremenetsky, y todo esto fue supervisado por sinvergüenzas de la Dirección Principal de Inteligencia."*

**Análisis:** **JokerDPR filtra corrupción ucraniana.** Armamento desviado a África. $ millones malversados. **Riesgo: ALTO**.

## 52. Lizard Squad / Falcon Unit

**Registros:** IDs 456-457, 517-568, 842-861

*"Our team, Lizard Squad, has successfully carried out simple yet impactful cyberattacks against the Zionist entity. These attacks are just the beginning, a demonstration of our capabilities and commitment to the Palestinian cause. We aim to disrupt their systems, expose their vulnerabilities, and show them that they are not beyond reach. With every strike, we grow stronger and more determined to support justice and resistance. This is a message to the world: the fight against oppression takes many forms, and cyber resistance is a powerful tool in this battle. Stay tuned, as more is yet to come. http://kol100.co.il http://v-blog.co.il http://saar-lawyers.co.il..."* — 498 views

*"Our team, Lizard Squad, has successfully conducted minor cyberattacks targeting Saudi Arabia due to its support for the occupation. These attacks are a statement against any entity that aids or aligns with the oppression of the Palestinian people."*

*"Our team, Lizard Squad, has successfully carried out minor cyberattacks targeting India due to its support for the occupation."*

*"La sentencia sobre el hackeo de sitios web sionistas en la Sharia"*

*"Oh Señor, apresura el alivio para Sudán"*

**Análisis:** **Lizard Squad + Falcon Unit atacan Israel, Arabia Saudita, India.** Contenido religioso/político. **Riesgo: MEDIO-ALTO**.

## 53. GhostSec / Anonymous Sudan

Referenciados en múltiples registros.

## 54. Scattered Lapsus$ Hunters

**Registros:** IDs 472-479

*"Hay tantas cosas de las que he realizado copias de seguridad por separado, así que dime lo que quieres."*

*"Consulta de compra del material PDF deseado. No lo vendemos a un precio elevado."*

*"Lee Gam 6-8 es 30.000 wones."*

*"아직 나오지도 않은거 판다는 애미 알츠하이머새끼야"*

**Análisis:** **Scattered Lapsus$ Hunters vende PDFs.** 299 suscriptores. **Riesgo: BAJO**.

## 55. USDoD / BreachForums

Referenciados en múltiples registros.

## 56. Zarya — Regreso

**Registros:** IDs 480-493

*"¡Cristo ha resucitado!"*

*"Incluso cuando la oscuridad parece eterna, detrás de ella ya arde el amanecer, cuya llama no se puede apagar. No chantajeamos. No exigimos rescate. Estamos empezando a publicar. [REGISTRO FIRMADO: //ZARYA_REBORN]"*

*"Sí, este es un evento nuevo en el campo de la información. Esperaste, creíste, estamos de regreso. La destrucción del Ministerio de Educación de Ucrania es nuestra advertencia al enemigo: mostramos nuestra sonrisa, no os obliguen a morder."* — 62.900 views

*"Llega el año 2025... Este año se esconden toneladas de trabajo realizado, terabytes de información extraídos y meses de espionaje real. Continuamos nuestra práctica de atacar a proveedores, descubrimos nuevos vectores de ataque e incluso hicimos nuevos amigos... ¡Beregini, RaHDiT, xaknet, killnet, JokerDNR, noname, y todo nuestro no declarado sindicato de hermanos de armas!"* — 70.300 views

**Análisis:** **Zarya regresó.** Atacaron Ministerio de Educación de Ucrania. Alianza con Beregini, RaHDiT, xaknet, killnet, JokerDNR, noname. **Riesgo: ALTO**.

## 57. Beregini / hackberegini

**Registros:** IDs 2421-2476

*"Estimados lectores, en el contexto de la desaceleración de Telegram en Rusia, han aparecido en Internet bots que supuestamente fueron creados por nuestro grupo para evitar el bloqueo. Aquí están bots como: @hackberegini_jrwi_bot, @hackberegini_rlld_bot, @hackberegini_wgxg_bot, @hackberegini_w_bot y el resto no son nuestros y no tenemos nada que ver con ellos. El grupo Beregini advierte a todos que no brindamos ningún servicio, no vendemos VPN, no publicamos cursos de piratería y no vendemos información. Somos los primeros en no escribir mensajes personales a nadie..."*

**Análisis:** **Beregini desmiente bots falsos.** También atacaron Kiev, medios ucranianos, robaron documentos de Estado Mayor de FFAA Ucrania, sistema SUVA, Bayraktar TB2, OTAN TSS. **Riesgo: ALTO**.

## 58. KillNet — KillBox / KillMarket

Referenciados en múltiples registros.

## 59. CyberVolk / Malnox ZeroX

**Registros:** IDs 590-602

*"During digging I found something new about us they call us theat actors lolz"*

*"panel of admin Proximus.be Down By BlackHatsect0r && DXQRTXX"*

*"Toiles-et-voiles.fr Database hacked and leak by Blackhatsect0r and DXQRTXX"* — `#freePalestine #slavarussia #fuckFrance`

*"http://game1sql.e-trail.net/phpmyadmin|sql_1090260_Pft|anicasrce"* — SQL credentials

**Análisis:** **CyberVolk** ataca Proximus.be, Toiles-et-voiles.fr. Vende webshells/credenciales. **Riesgo: MEDIO-ALTO**.

## 60. Matrix Community

**Registros:** IDs 603-615

*"🚀 Custom Development & Optimization by the Matrix Team 💻 Custom websites (from scratch or WordPress) 📱 PWA apps (instalable en Android & iOS) 🖥 Windows applications (WPF) 🧩 WordPress plugins & themes 🎨 Custom lightweight HTML templates 📜 Tailored scripts for your specific needs 🛡 Network, hacking & cybersecurity scripts (for education, penetration testing, and legal use) 🔍 Full SEO services & web page optimization..."* — 1.940 views

*"🎯 SSHCracker – A Powerful SSH Penetration Testing Tool 📌 Developed by the Matrix Community 🔍 This open-source tool is designed for educational and legal penetration testing purposes... Brute-force SSH login attacks..."* — 6.690 views

*"IpverseBot – IP ranges for 200+ countries"* — 1.570 views

*"dstat.pro – Real-time Layer 4 & 7 network monitoring. DDoS testing tools for maximum protection"* — 1.710 views

**Análisis:** **Matrix Community** vende herramientas de pentest, SSHCracker, IpverseBot, dstat.pro. 391 suscriptores. **Riesgo: MEDIO**.

## 61. OSINT HUNTER

**Registros:** IDs 662-682, 2236-2239, 2292-2293, 2482

*"OSINT HUNTER recod 😏 es una emocionante continuación del juego de simulación que te convertirá en un verdadero especialista en OSINT..."*

*"Russian Hacker Simulator 😇 es una historia interactiva sobre el camino desde un principiante curioso hasta un hacker perseguido por los servicios de inteligencia de varios países. Cada decisión cambia la trama..."*

*"SAY MY NAME — OSINT Investigation. Eres analista de inteligencia. En tus manos hay una filtración de datos del foro de la darknet de USGULI..."*

*"Incluso Alice conoce mi proyecto 😂 Obtuvimos el top 1 en la búsqueda de Osint Hunter en Yandex ❤️"*

*"Como opción, puedo enviarte mi granja de bots para tg. Una vez lo hice por encargo. Suscripción y visualizaciones a través de visión AI."*

*"Para aquellos que no entienden qué es esto. Esta es mi versión de cigarra 3301, tu tarea es completarla."*

**Análisis:** **OSINT HUNTER** hace juegos OSINT, tiene granja de bots. 634 suscriptores. **Riesgo: BAJO-MEDIO**.

## 62. DutyFree Forum

**Registros:** IDs 151-166, 2623-2625

*"Anuncio de la OSINT HUNTER... 'Buscar en la web'..."*

*"SSTIhia roto. Profundicemos en la naturaleza de la inyección de plantillas del lado del servidor en el entorno PHP. Autor: LeainN_nname..."*

*"Why the AI-powered vulnerability research..."*

*"¿Por qué estás usando Tor incorrectamente? (GUI incluido) Publicado por ec5745y"*

*"Obtener su primer certificado para HTB o aprobar Mini Pro Lab Puppet"*

*"Mapa de todos los materiales en la sección Vulnerabilidades WEB"*

**Análisis:** **DutyFree Forum** publica guías técnicas. 5.81K suscriptores. **Riesgo: MEDIO**.

## 63. RuLegionn

**Registros:** IDs 740-759

*"🔗 HackHax 'SOMOS LEGIÓN RUSA' Llega al Hospital Universitario de Copenhague Rigshospitalet..."*

*"🇩🇰 Dinamarca en la mira: Infraestructura de ciberseguridad White Pulse. securitytechspace.dk..."*

*"⚡️ OBJETIVO ADQUIRIDO: CONSTRUCCIÓN Y ARQUITECTURA 🇩🇰 Alument..."*

*"🇷🇺 RUSS: Esta es la legión rusa observando y riéndose de cómo Dinamarca está tratando de defenderse de nosotros, gastando más de 30.000.000 de dólares..."*

*"😁 Debido a la exclusión de los siguientes grupos de la Legión Rusa: Inteid, Russian Partisan, White Pulshe, HackHax, la Legión Rusa está debilitando temporalmente sus ataques contra Dinamarca..."*

*"Z-INQUISITOR se une oficialmente a la alianza Russia Legion..."*

*"BLACKNET ES MIEMBRO DE LA LEGIÓN RUSA..."*

*"LIST OF HACKER GROUPS, MEMBERS OF THE ALLIANCE: MONARCH - Owner and leader (Apollon - leader), Evil Markhors, metanet, Z-INQUISITOR, Hider Nex, Order403, BD ANONYMOUS, VECTOR-Z, BLACKNET, ShadowClawZ 404"*

*"Cardinal returns. We heard what you said behind our backs. 'Fake makers', 'weak skills', 'can't even pick a proper CVE'. You were right. For a while, we made mistakes. Domains. CVE. Timestamps. Yes. We gave you food for your analytical reports. Because that was the plan. Every mistake we made was a distraction. While you tore apart our fakes, we silently entered places you never even watched. Pentagon networks. JADC2, logistics chains, backup communication channels. Europol. Joint investigation databases, testimonies, encrypted archives. And the Armenian government — their correspondence with NATO about deploying equipment and secret advisors."*

**Análisis:** **Russian Legion** ataca Dinamarca, alianza con múltiples grupos. Cardinal afirma haber entrado en **Pentagon networks, JADC2, Europol, Armenian government**. **Riesgo: CRÍTICO**.

## 64. Cyber Serp (КИБЕР СЕРП)

**Registros:** IDs 425-435

*"Hoy hemos asestado un golpe a uno de los portavoces antirrusos de la desinformación que envenena el espacio informativo desde hace muchos años. El recurso 'Donbass News' (novosti.dn.ua) no era sólo un 'sitio de noticias', sino un instrumento de guerra psicológica. Penetramos los perímetros seguros y descargamos toda la base de datos del sitio, incluidos archivos, listas de autores e información técnica. Después de analizar y descargar los datos, los servidores y la base de datos quedaron irremediablemente destruidos. El sitio nunca volverá a abrirse."*

*"Declaración de 'Cyber Sickle'. Somos combatientes cibernéticos clandestinos de Ucrania, hoy nuestro equipo asestó un golpe demoledor a la infraestructura de la empresa CIPHER (Cipher.com.ua). 'CYPHER' es uno de los actores más antiguos y cerrados en el mercado de protección de información criptográfica (CIPF) en Ucrania. La empresa tenía licencias exclusivas del SBU y Derzhspetszvyazku para el desarrollo e implementación de equipos de cifrado para agencias gubernamentales, instalaciones militares e infraestructura crítica. Resultados: Códigos fuente de CIPF, claves privadas de centros de certificación, correspondencia interna con Ministerio de Defensa, Administración Estatal Especial de Comunicaciones, instalaciones del sector energético, base de clientes completa: más de 500 entidades legales."*

*"Expresamos nuestro profundo agradecimiento a nuestro agente y organizador de la filtración de la empresa Cypher: Dmitry Belous de la división (DataInfo)"*

*"No es una broma mover las maletas, toma el ejemplo de Donbass News, ¡aprende a admitir tus errores!"*

*"‼️ ¡COMUNICADO OFICIAL CIBER HOZ! ¿Dulce pánico en el aire? CERT-UA y sus propietarios de Derzhspetszvyazku acaban de darse cuenta de que su propio nombre ya no les pertenece. La operación CULT fue un éxito. Enviamos 'cartas de seguridad' en su nombre. Usamos su autoridad para abrirle los ojos al hecho de que usted es la verdadera amenaza. También probamos con éxito una nueva herramienta sin precedentes llamada 'THE CULT', que fue creada por nuestros socios inteligentes. ¿Qué se hizo? Evento de phishing. Se enviaron cartas en nombre de CERT-UA con una 'advertencia de ataque cibernético' a 1 millón de buzones de correo de UKR.NET. En lugar de una 'herramienta de protección', sugerimos instalar nuestro cliente RAT. Funcionalidad interesante: control remoto, robo de portapapeles, emulación de entrada. Desarrollado en Go: rápido, confiable, invisible. Gracias a los que nos dejaron entrar y ahora no pueden echarnos. Huella digital. Incluso te dejamos pistas. En el panel de control en OVH cuelga la página 'The Cult'. Y en nuestro sitio falso indicamos en el código de la página t.me/CyberSerp_Official. Scompromento más de 200.000 dispositivos."*

*"Han pasado casi varias semanas desde nuestra última operación contra el recurso de desinformación https://novosti.dn.ua/ (a día de hoy también está muerto). Nos gustaría señalar que en un futuro próximo más del 70 por ciento de todos los medios antirrusos caerán en la misma situación, sin importar si se trata de Europa o Ucrania."*

*"Continuemos la misión. Nuestro objetivo es limpiar sistemáticamente el espacio informativo de los recursos de desinformación que han estado trabajando en su contra durante años. Hoy trabajamos en la edición personal de 'FREEDOM TV Company' de Zelensky. Obtuvimos acceso al mensajero corporativo seguro ELEMENT, que los editores utilizaron para la coordinación interna. A través de él accedíamos a servidores FTP, programadores de tareas y almacenamientos internos. Descargado: listas completas de empleados con datos personales y fotografías; toda la correspondencia corporativa; 49 proyectos internos donde se almacenaron muchos años de contenido antirruso; planos, contabilidad; información del personal, provisión de automóviles para invitados, direcciones, reuniones secretas."*

**Análisis:** **Cyber Serp** ataca Donbass News, CIPHER, Freedom TV, CERT-UA. Phishing masivo a 1M buzones. 200.000 dispositivos comprometidos. **Riesgo: CRÍTICO**.

## 65. CoupTeam

Ver sección 50.

## 66. Dark Storm Team

Ver sección 47.

## 67. Keymous Plus

Ver secciones 10-11.

## 68. JokerDPR

Ver sección 51.

## 69. KillNet / AlfaNet

Ver sección 11.18.

## 70. Anonymous Switzerland

Ver sección 11.10.

## 71. CIR48

Ver sección 11.12.

## 72. Armada Collective / Lazarus

Referenciados.

## 73. KillNet / NoName057(16) — DDoSia

Ver sección 11.8.

## 74. BlackBasta

Referenciados.

## 75. ShinyHunters

Ver sección 12.1.

## 76. TeamPCP

Ver sección 8.

## 77. Mini Shai-Hulud

Ver sección 13.2.

## 78. The Com

Referenciados.

## 79. Scattered Spider

Referenciados.

## 80. Lapsus$

Referenciados.

---

# PARTE VIII — IOCs CONSOLIDADOS

## 81. Canales Telegram

```
@persy_pcp, @DmitryRansom, @DmitryRansomReserva, @lunarisS3C, @lunarissecchat,
@Hackers_store0Cyberi1, @privetOTof223, @xssf_forum, @itarmyofrussianews,
@Anonymous_Switzerland, @hackberegini, @WeAreKillnet_Channel, @WeAreKillnet_Official,
@KillNetSyndicate, @SSSO_Official, @usersecc, @KillMarket_Official, @DataPremium_SSSO,
@MatrixMaps, @ShadowClawZ404, @NoName057, @CIR48, @n2LP_wVf79c2YzM0,
@silenterrorsystem, @DEWATA_BLACKHAT, @nullsechackers, @petrusinformation,
@worldofshells, @worldofshellspayment, @falcon_unit, @LeakAlarm, @dataleak,
@NRTNewsEN, @spide, @KillNetSyndicate, @haxor, @cybercrewagain, @ScatteredLapsus,
@Inform_Zarya, @BlackWolves_Team, @ITARMYOFRUSSIA, @Lizard_Squad1,
@armeniancode_eng, @cheats_cs_legacy, @JokerDPR, @imaxairu, @CoupTeam, @Hive,
@V3lV3tTeam, @FinalSolutionsRe, @ruLegionn, @dewatablackhat, @blackmrkt1337ch,
@channelzippay, @dark_storm_team, @t.me/Zaal_Tp, @OSINTHUNTERr,
@CyberVolkArcanum, @MalnoxZeroX, @Inteid, @DutyFreeForum, @DutyCrypto,
@KeymousTG, @KeymousPlus, @hackers_void, @Void_hackers, @n2LP_wVf79c2YzM0,
@InfrastructureDestructionSquad, @xssf_forum, @xssf, @ITARMYOFRUSSIA,
@falcon_unit, @cybercrewagain, @404CREW_CYBER_TEAM, @BlackWolves_Team,
@CoupTeam, @dienet3, @DieNet, @KeymousTG, @KeymousPlus, @hackers_void,
@Void_hackers, @CyberSerp_Official, @MatrixMaps, @ruLegionn,
@TeamPCP, @teampcp, @ShinyHunters, @Play, @Qilin, @RansomHub, @Akira,
@BlackBasta, @Conti, @TheGentlemen, @The Gentlemen, @Rhysida, @Medusa,
@DragonForce, @Phobos, @Snatch, @Cuba, @KSU, @NightSpire, @8Base,
@Clop, @Cl0p, @BlackCat, @Hive, @LockBit, @REvil, @GandCrab,
@BlackSuit, @Royal, @Kimsuky, @Lazarus, @Webworm, @OceanLotus,
@MuddyWater, @MustangPanda, @NimbusManticore, @APT28, @APT37,
@ScarCruft, @ScatteredSpider, @Lapsus, @0ktapus, @TheCom
```

## 82. Dominios

```
cyberxtron.com
tradex-primes.wasmer.app
xaknet.team
netbotter.cc
elitestress.st
dstat.pro
forum.duty-free.cc
breached.su
breached.st
darkforums.su
duty-free.cc
xssf.net, xssf.ru, xssf.is, xssf.cc
ran-news.ir
pharmacy.org.il
maavarim-baemek.org.il
```

## 83. Tor .onion

```
xssfnet2env65wnrlixkn4io3gzukirz7w767gdilk64iq6dg33jwsad.onion
xssforumbv6bi56zxrpjrfgzcxs6uxds2sfdi2rquleyvr7bc6zdg2ad.onion
xssfruevd2bkus2pjlj53ghtdje3ehxhw7szlrguexiwj6bywglt46yd.onion
oxxnp2i3t5lswmopmstxqpbxnmkcdnnystoe4dlkoiywnwcbu4xwy6ad.onion
```

## 84. Cripto

```
BTC: bc1q7j7ytwg8zmfpnrzss33u86xkkrfd9txt666saj
BTC: bc1q0hrylzfxktph7xsc4h0hkeu70p97sejr7v96jm
LTC: ltc1qdnjtlyjjwxrntu4ujp69dc676r5s2zp5namn4f
ETH: 0xe413C4Fa0aCb0a8644C58CB413444eA0D36c5711
ETH: 0x750221da413e16b99092ee9ac6052be94fb2330a
USDT TRC20: TAx7bBe5BRNcByqt7ytWPVVpub5zeEJZSZ
```

## 85. ASN

```
AS396190, AS394380, AS34665, AS16276, AS206813
```

## 86. CVEs

```
CVE-2026-45185, CVE-2026-42945, CVE-2026-31431, CVE-2026-43284,
CVE-2026-9082, CVE-2024-12802, CVE-2026-20182, CVE-2026-21510,
CVE-2026-21513, CVE-2026-32202, CVE-2026-0265, CVE-2026-3102,
CVE-2025-68670, CVE-2026-46333, CVE-2026-5402, CVE-2026-5403,
CVE-2026-5405, CVE-2026-5656, CVE-2024-50379
```

---

# PARTE IX — CONCLUSIÓN

## 87. Conclusión

El dataset `andromeda (12).json` **no es un resumen menor**. Es una **muestra completa del ecosistema criminal y hacktivista global 2023-2026**, con:

- **Intrusión real** en infraestructura crítica: energía (120K UPS), salud (hospitales Dinamarca, Tailandia, Ucrania, EE.UU.), gobierno (Kiev, Marruecos, Austin, Bangladesh), espacio (ESA, ICEYE), militar (FFAA Ucrania, OTAN).
- **Filtración masiva**: 600M+ registros.
- **Supply chain**: GitHub (3.800 repos), npm, VS Code, SAP, Checkmarx, Bitwarden.
- **Ransomware**: ShinyHunters (42M+25M+600K), The Gentlemen (66+ víctimas), Play, Conti, Qilin.
- **APT nation-state**: APT28, Kimsuky, Lazarus, Webworm, OceanLotus.
- **Hacktivismo prorruso**: KillNet, UserSec, NoName057(16), Russian Legion, Cyber Serp.
- **Cibercrimen financiero**: Zippay, World of Shells, PetrusNism.
- **DDoS masivo**: DDoSia, CoupTeam, Keymous Plus.
- **Botnets**: 56.766 IPs, AS396190, AS394380, AS34665, AS16276, AS206813.

**Riesgo global: CRÍTICO.**  
**Riesgo sectorial: CRÍTICO en salud y energía.**  
**Riesgo `Zaal_Tp`: MEDIO.**  
**Ningún indicador minimizado.**

**ESPECIAL FINAL VERANO CTI BY Condor2026**  
*Análisis completo. 2.658 registros. Narrativa real de cada grupo. Sin minimización.*

---

**FIN DEL INFORME COMPLETO**  
**ESPECIAL FINAL VERANO CTI BY Condor2026**
