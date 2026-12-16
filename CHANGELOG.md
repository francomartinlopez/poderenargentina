# Cambios

## 02/12/2026 (normas, carga semanal)
- Normas, carga semanal: 4 normas nuevas. Nación: RG ARCA 5930/2026 (prórroga al 18/12/2026 de la solvencia con garantías de los operadores aduaneros) y Comunicación A 8512 del BCRA (ingreso de divisas de los vehículos del RIGI). Río Negro: Ley Impositiva 2027 (sancionada el 26/11/2026, sin número publicado). Mendoza: Ley Impositiva 2027 (sancionada el 1/12/2026, sin número publicado). Sin cambios de funcionarios. No se encontró todavía el número de las leyes sin número publicado (Neuquén, Impositiva 2027 y tierras bajo riego; Buenos Aires, sudoeste; Chubut, convenio con YPF; Santa Cruz, incentivos petroleros; Neuquén capital, Parque Industrial). Santa Fe (Tributaria 2027), Córdoba (paquete 2027), Buenos Aires (Impositiva 2027) y el Presupuesto nacional 2027 siguen en trámite y no se cargan. 81 normas.
- Normas, carga mensual 2026-12 (05/12/2026): 5 normas nuevas. CABA: Ley Tarifaria 2027 y cambios fiscales (sancionada el 3/12/2026, sin número publicado; tope de la exención de Ingresos Brutos a la industria y anticipos de la gastronomía). Bahía Blanca: Ordenanza 22.423 (exención de Seguridad e Higiene y Construcción por ocho años a la planta de Fertil Pampa). Luján de Cuyo: Ordenanza 15.214 (suma rubros a Seguridad, Higiene y Salubridad y fija el derecho por antenas). Trelew: Ordenanza Tarifaria 2027 (sancionada el 27/11/2026, sin número publicado). Neuquén: Ordenanza Tarifaria 2027 (aprobada en diciembre de 2026, sin número ni fecha exacta publicados; no va a datos-informe.json hasta completar el día). Sin verificar o en trámite, no se cargan: presupuesto y tarifaria 2027 de Córdoba y de Rosario (sin sanción encontrada), Rawson y Puerto Madryn (tarifarias 2027 sin fecha ni detalle para empresas) y los esquemas 2027 del Gran Mendoza (anunciados, sin ordenanza). Las URL no se pudieron probar con curl (el proxy no deja salir); se confirmaron con la lectura web. Sin cambios de intendentes. 86 normas.
- Normas, carga semanal (09/12/2026): 6 normas nuevas, todas nacionales. RG ARCA 5931/2026 (ampliación de la zona franca minorista de Puerto Iguazú en Posadas), RG ARCA 5932/2026 y 5933/2026 (devolución del IVA a exportadores aplicada a pagos aduaneros y créditos aduaneros, desde el 11/01/2027), Resolución ME 2101/2026 (DJVE agrícolas), Resolución ENRGE 998/2026 (organismos de certificación de gas) y Resolución ME 2027/2026 (adhesión de Argentina LNG al RIGI, del 26/11/2026, que había quedado sin cargar). Neuquén: la Ley Impositiva 2027 es la Ley 3589. Mendoza: resumen de la Ley Impositiva 2027 ampliado (Sellos de 1% a 0,75%); sigue sin número publicado. Sin cambios de funcionarios. Sin sanción todavía: tributarias 2027 de Santa Fe, Córdoba, Buenos Aires, Catamarca y Jujuy. No se pudo leer el Decreto 1438/2026 (Boletín Oficial del 2/12/2026) para ver si corresponde cargarlo; siguen sin número las leyes de Río Negro (Impositiva 2027), Buenos Aires (sudoeste), Neuquén (tierras bajo riego), CABA (Tarifaria 2027), Chubut (convenio con YPF) y el decreto petrolero de Santa Cruz. 92 normas.
- Normas, carga semanal (16/12/2026): 6 normas nuevas. Nación: RG ARCA 5934/2026 (adelanta al 23/12/2026 los vencimientos del 24 y el 29 de diciembre), RG Conjunta IGJ-ARCA 5935/2026 (trámite digital único para inscribir sociedades y asignar la CUIT) y Resolución ME 2131/2026 (integración del Comité Evaluador del RIGI). Río Negro: la Ley Impositiva 2027 es la Ley 5934 (Boletín Oficial del 10/12/2026) y se suma la Ley 5917 (base presunta de Ingresos Brutos para motos nuevas). Chubut: reforma del Código Fiscal y Ley de Obligaciones Tributarias 2027 (sancionadas el 12/12/2026, sin número publicado). Sin cambios de funcionarios. Sin sanción todavía: tributarias 2027 de Santa Fe (media sanción de Diputados; Senado), Córdoba (segunda lectura prevista para el 22/12), Buenos Aires (dictamen del 11/12; sesión prevista el 17/12) y Jujuy. Siguen sin número las leyes de Mendoza (Impositiva 2027), CABA (Tarifaria 2027), Buenos Aires (sudoeste), Neuquén (tierras bajo riego), Chubut (convenio con YPF) y el decreto petrolero de Santa Cruz; sigue sin leerse el Decreto 1438/2026. Las URL no se pudieron probar con curl (el proxy no deja salir); se confirmaron con la lectura web. 98 normas.

## 27/11/2026 (Marco)
- Página nueva «Marco» en el menú: el texto completo (el eje internacional desde 1991, la Argentina en ese marco, el largo plazo, lo que se le discute, la tesis, cómo se gobierna, el marco teórico, cómo se mide, resguardos y cómo se lee), editable en `fuente/marco.md`; el generador lo convierte en `data/marco.html`.
- El gráfico de participación electoral 1946–2025 va dentro del texto del Marco, en «El padrón que se va», y sale de la página «Elecciones».
- «Plan» sale del menú: es de uso interno. La página sigue disponible en `#plan`.

## 27/11/2026 (participación electoral)
- Gráfico de la participación electoral en las elecciones nacionales de 1946 a 2025 (presidenciales, balotajes, legislativas y primarias), con el porcentaje del padrón que votó y el que votó por algún candidato, notas de las elecciones clave, tabla de datos, salvedades y fuentes. Serie armada por Franco en `fuente/participacion.py`; el generador la publica en `elecciones.part` de `data/territorio.json`.

## 25/11/2026 (datos para informes, fechas)
- Ley 5956 de Catamarca (CAMYEN): fecha de publicación completa, 25/8/2026, según el Digesto provincial (Decreto 890). Con esa fecha queda fuera de la ventana de 90 días de `datos-informe.json`.
- `scripts/datos_informe.py` ya no publica fechas sin día: si una norma reciente tiene solo el mes, avisa y la deja afuera hasta completarla; y controla que todas las fechas del archivo sean AAAA-MM-DD.

## 25/11/2026 (datos para informes, versión 1.3)
- `datos-informe.json` pasa a la versión 1.3 de la especificación: grupo «Normas nuevas para empresas por provincia» (13 provincias relevadas, último mes completo), con `tipo_valor`, `frecuencia` y `comparar`. Sin serie hasta tener 13 meses completos de relevamiento.

## 25/11/2026 (normas, carga semanal)
- Normas, carga semanal: 15 normas nuevas (12 nacionales: RG ARCA 5922, 5923, 5924, 5927 y 5928, Decreto 1366/2026 del RIGI, resoluciones ME 1976 y 1977 de adhesiones al RIGI, SE 311, SICyPyME 461 y 500 y SENASA 957; Buenos Aires, ley del sudoeste; Neuquén, Ley 3588 y ley de tierras bajo riego). San Juan: Ley 2827-M. Recaudación: Neuquén (Lavaggi), Río Negro (Palmieri) y Chubut (ARECH, Asnaghi). 77 normas.

## 25/11/2026 (datos para informes)
- Nuevo `datos-informe.json` en la raíz para la web de informes de Plexum (especificación v1.2, apartado 4): normas de los últimos 90 días y cambios de autoridades como novedades; agenda con elecciones provinciales de los próximos 60 días. Lo genera `scripts/datos_informe.py` junto con el resto de los datos.
- La ficha de provincia muestra desde cuándo está un funcionario cuando la fecha tiene fuente (por ahora, Kresteff en Chubut).

## 25/11/2026 (funcionarios, segunda ronda)
- Energía de Córdoba (Ministerio de Infraestructura, Fabián López) y de Salta (Secretaría de Minería del Ministerio de Producción y Minería); Minería de Chubut (Dirección General de Minas y Geología). 42 funcionarios.
- Ocho funcionarios más (39 en total): Producción de CABA (Lombardi), Catamarca (Zeballos), Chubut (Kresteff), Santa Cruz (Ricci) y Jujuy (el ministerio); Energía de Jujuy (Pizarro); Rentas de Chubut y San Juan.

## 25/11/2026 (tarde)
- RIGI: total confirmado con Argentina LNG (aprobada el 20/11/2026): 28 proyectos y unos USD 126.900 M. Es suma propia (27 aprobados al 9/11 más Argentina LNG) hasta que haya un total oficial; la portada lo aclara.
- Normas: se completan los números de la ley del GNL de Neuquén (3566) y la de hidrocarburos de Mendoza (9744); se suman Río Negro (Ley 5848, Argentina LNG), Neuquén (Ley 3542), Córdoba (leyes 11089 y 11090), San Juan (Ley 2803-I), Santa Cruz (Ley 3996), Chubut (Código Fiscal), Avellaneda (Impositiva 2026), Neuquén capital (Parque Industrial) y San Martín de los Andes (baja de la tasa comercial). 62 normas.
- Funcionarios: Recaudación de CABA, Córdoba, Santa Fe, Neuquén, Salta, Jujuy y Santa Cruz; Producción de Buenos Aires y Mendoza; Energía de Neuquén, Santa Fe y Santa Cruz.
- Actores, novena tanda: Instituto Patria, La Voz del Interior, Roemmers, FARN y FATLyF (403 actores, 633 relaciones).

## 2026-11-25 (b) · Bloques internacionales, paso austral y octava tanda
- Actores divididos por bloque (transoceánico, pendular, euroasiático, independiente y transnacional): columnas y filtro en la página «Actores», motivo y vínculos con potencias en cada ficha, reparto por bloque en cada provincia (`fuente/bloques.py`).
- Diez actores alineados con el bloque que tienen en el mapa global (Cargill, Bunge, COFCO, Rio Tinto, Toyota, BBVA, Santander, AEA, Corporación América y Los Monos) y Fundación Faro corregida a transoceánico.
- Nuevo punto de fricción: paso interoceánico austral (Drake, Beagle y Magallanes). La estación china de Neuquén suma a la CLTC, la embajada china y la de EE.UU.
- Octava tanda: CLTC, Edesur (Enel), El Tribuno (Salta) y Fundar, con seis relaciones con fuente (398 actores, 626 relaciones).

## 2026-11-25 · Normas para empresas
- Nueva página «Normas»: 52 normas que afectan a las empresas en tres niveles (20 nacionales, 23 provinciales y 9 de localidades), con número, fecha, emisor, lugar, rubro, resumen y fuente; filtros por lugar y por rubro.
- Las fichas de provincia, ciudad y partido muestran sus normas; las de provincia, además, los funcionarios que regulan producción, energía, minería y recaudación (`fuente/normas.py`).
- Carga semanal de normas nacionales y provinciales y mensual de municipales (tareas programadas).

## 2026-11-23 · Actualización trimestral 2026-11

- Corte al 23/11/2026; próxima revisión el 23/2/2027. Sin cambios de gobernadores ni de ciudades (99); el validador no deja avisos pendientes y la lista VERIFICAR está vacía.
- Elecciones 2027: Chubut convocó a elecciones provinciales para el 21 de marzo de 2027, sin primarias y con nuevo Código Electoral (decreto del 20/11/2026). Son cinco las provincias con fecha.
- Fricción: Presupuesto 2027 con el decreto que modifica el presupuesto vigente (recorte de $200.000 millones a Coordinación Fiscal con las Provincias) y la sesión prevista el 25 o el 26/11; desdoblamiento con el hito de Chubut.
- Relaciones (620): Argentina LNG (YPF, Eni y XRG) aprobado en el RIGI el 20/11/2026 (Economía–YPF, Eni–YPF y Tenaris–YPF por los caños). Máximo Kirchner y Kicillof pasan de enfrentamiento a relación ambigua tras el acuerdo por el PJ bonaerense.
- Sitio: sufijo de caché `?v=20261123`.

## 2026-11-20 (r) · Séptima tanda: energía, salud, sindicatos, Justicia y presencia por provincia

- Actores (394, con 617 relaciones): Central Puerto, TGS, Pecom, OSDE, Swiss Medical, CILFA, Claro, UATRE, CONADU, SOMU, IDEA, ADEFA, Fundación Faro, Observatorio de la Deuda Social (UCA), Cámara Federal porteña, Corte Suprema de Santa Fe y Procuración del Tesoro (`fuente/actores_mas7.py`). Externos sin ficha nuevos: América Móvil, Empresas Copec y Moolec.
- Relaciones con fuente para Globant, San Lorenzo, Supervielle, Arauco y Bioceres. Siguen sin relación Cadena 3, CIPPEC y Sancor Seguros.
- Presencia (`fuente/presencia.py`): las provincias donde opera cada actor fuera de la de su sede, a partir de los puntos de fricción, de las relaciones con actores provinciales y municipales y de una lista con fuente. Los líderes, gobiernos y organismos nacionales no reciben presencia derivada. Se ve en el panel de cada provincia («Con presencia en la provincia») y en la ficha del actor.

## 2026-11-20 (q) · Sexta tanda: Estado, Justicia, sindicatos, cámaras y RIGI por provincia

- Actores (377, con 583 relaciones): Secretaría Legal y Técnica, PAMI, CAMMESA, Enarsa, Agencia Nacional de Puertos y Navegación, Cámara Nacional Electoral, Suprema Corte bonaerense, Procuraduría de Investigaciones Administrativas, UTA, SMATA, SUTEBA, UTHGRA, CAME, CAEM y Greenpeace (`fuente/actores_mas6.py`). Seaboard entra como externo sin ficha.
- Relaciones con fuente para 14 actores que estaban aislados (intendentes de Neuquén, Salta, San Luis, Posadas, San Miguel y Almirante Brown; Ford, Volkswagen, Yacyretá, Costantini, Perfil, Fundación Mediterránea, Credicoop y Tabacal).
- Fricción: fecha con mes en los hitos que solo tenían año (base china, hidrovía, Dock Sud, Andalgalá, Los Nihuiles); los hitos de Andalgalá eran de 2022 y se corrigió el texto. Las cronologías se ordenan por fecha.
- Intendentes del conurbano: la ficha dice la población del partido (Censo 2022) en lugar de la frase repetida.
- RIGI por provincia en el panel de economía (Neuquén, Río Negro, San Juan, Catamarca, Buenos Aires y Salta).

## 2026-11-20 (p) · Sugerencias aplicadas: puntaje, influencias, fricción, Elecciones 2027 y 44 actores

- Puntaje: el componente de categoría promedia el teórico del mapa global con el relevado en las relaciones argentinas. El Ministerio de Defensa y el de Seguridad pasan a ser «Organismo de gobierno» y la capacidad material queda en el Ejército, la Armada, la Fuerza Aérea y las fuerzas federales. Los intendentes usan una regla única por población. Los gobiernos de Buenos Aires, Córdoba y Santa Fe se ajustan a su población y a sus recursos propios. Mercado Libre baja de 3 a 2 en dinero (la parte financiera está en Mercado Pago).
- Neutralidad y fuentes: sin «el empresario más poderoso» ni «uno de los gremios más poderosos»; Techint–Milei pasa a enfrentamiento con el hecho fechado (caños de Welspun, enero de 2026). Se reemplazaron las páginas de etiqueta por notas puntuales (aporte de Sigman, Pérsico, Fuerzas del Cielo, Germán Martínez, Brito, Alconada Mon, aceiteros, Lago Escondido) y las fuentes de Wikipedia del FMI, el swap con EE.UU. y el swap con China. El hito de la CGT pasa a noviembre de 2025. José C. Paz: ficha con fuente de la licencia de Ishii.
- Influencias: India entra en la lista de potencias (primer destino de Santa Fe y San Juan). Potencia dominante solo con suma de 3 o dos canales; comercio con tope de 1 en provincias que casi no exportan. Inversión del país medida con el stock del BCRA (EE.UU. primero; España y Países Bajos después). TotalEnergies y Harbour en Tierra del Fuego.
- Fricción (33 puntos): Ley de Glaciares, intervención del puerto de Ushuaia, juicio por YPF, Presupuesto 2027, desdoblamiento electoral, causas Cuadernos, ANDIS y $LIBRA (solo resoluciones judiciales), Vicentin, represas de Santa Cruz y acuerdo comercial con EE.UU.; Sea Lion en Malvinas, con Israel como potencia.
- Página nueva «Elecciones 2027»: fecha y desdoblamiento por provincia, con fuente. RIGI en el panel del país (27 proyectos, USD 76.173 millones).
- Actores (362, con 543 relaciones): intendentes de las 22 capitales con ficha verificada, Mar del Plata y Bahía Blanca; Bornoroni, Rosenkrantz, Ishii, Scaglione y Telefe; Toyota, Ford, Volkswagen, Tenaris, Ternium, Arauco, Tabacal, Sancor Seguros, Louis Dreyfus, Bunge, Zijin, Ganfeng, McEwen, Barrick y Adecoagro. Externos nuevos: los del mapa global (Pentágono, JPMorgan, BlackRock, OpenAI, Glencore, SpaceX, Shell, BP, TotalEnergies, BHP, Banco Mundial, ENI) y otros sin ficha global (Burford, Navitas, Rockhopper, Gezhouba, Welspun, Tether, USTR, CNOOC, Sur Energy).

## 2026-11-19 (o) · Conexiones: fricción, influencias y fichas del conurbano

- Fricción (22 puntos): tres nuevos con cronología y fuente: privatización del Belgrano Cargas (cerealeras, Rio Tinto, exclusión de empresas chinas, salida de Grupo México), privatizaciones eléctricas (Transener y Los Nihuiles: Neuss, Brito y Mindlin) y la protesta salarial de la Policía de Santa Fe (febrero de 2026). Los actores nuevos se suman a Malvinas, la Antártida, la Base Naval de Ushuaia, la Milla 201 (Armada, Fuerza Aérea, Estado Mayor Conjunto), la hidrovía (Jan De Nul) y Rosario (Policía de Santa Fe).
- Influencias: ICBC suma a China en deuda y finanzas y JetSMART a EE.UU. en inversión, en el nivel país; Jan De Nul suma a la Unión Europea en presencia en Santa Fe. EE.UU. sigue como potencia dominante en el nivel país (7 contra 5 de China).
- Fichas de partido: doce nuevas (Esteban Echeverría, Escobar, Malvinas Argentinas, San Miguel, Vicente López, San Isidro, San Fernando, José C. Paz, Morón, Hurlingham, Ituzaingó y Berazategui) con cabecera, actividad, intendente, espacio político y fuente. Correcciones: Tigre (Zamora jugó con Somos Buenos Aires en 2025, no con Fuerza Patria), Tres de Febrero (Rodrigo Aybar a cargo), Florencio Varela, San Martín y Merlo con su espacio; Rosario, el cordón de San Lorenzo, Tigre y Ezeiza suman sus actores nuevos.

## 2026-11-19 (n) · Intendentes del conurbano: espacio político y los que faltaban

- Cuatro intendentes más (318 actores y 494 relaciones): Damián Selci (Hurlingham, La Cámpora), Pablo Descalzo (Ituzaingó, MDF), Carlos Balor (Berazategui, completa el mandato de Juan José Mussi, MDF) y Juan Andreotti (San Fernando, Frente Renovador).
- Cada intendente cargado en la tanda (m) suma su espacio con fuente: MDF (Sujarchuk, Watson, Moreira, Ghi), Liga de Intendentes (Granados), Unión Federal (Gray), cercanos a Cristina y Máximo Kirchner (Nardini, Menéndez), Somos Buenos Aires (Zamora), PRO (Soledad Martínez, Ramón Lanús) y vecinalismo (Jaime Méndez); en Almirante Brown, Fabiani está a cargo por la licencia de Cascallares. Sin dato de espacio: Lorena Espina (José C. Paz).

## 2026-11-19 (m) · Categorías chicas completas, referentes que faltaban, Neuss, bancos e intendentes

- Actores (`fuente/actores_mas4.py`): 54 nuevos, hasta 314, con 479 relaciones con fuente.
- Referentes: Elisa Carrió, Horacio Rodríguez Larreta, Martín Lousteau, Luis Juez, Myriam Bregman, Gerardo Morales (hoy en Shenzhen), Dante Gebel y Jorge Ferraresi. Macri, Massa, Bullrich, Cristina y Máximo Kirchner ya estaban.
- Partidos: Coalición Cívica, Fuerza Patria, Movimiento Derecho al Futuro, Consolidación Argentina, MPN y Encuentro Misionero (7 a 13).
- Fuerzas Armadas: Ejército (Zarich), Armada (Romay), Fuerza Aérea (Valverde) y Estado Mayor Conjunto (Dalle Nogare), dependientes del Ministerio de Defensa (1 a 5). Inteligencia: la UIF (Matías Álvarez, Decreto 291/2026).
- Logística: Jan De Nul y Servimagnus (hidrovía por 25 años), Belgrano Cargas (apertura de ofertas el 21/12/2026), JetSMART y Flybondi (en concurso) (2 a 6). Tecnología: Mercado Pago, Satellogic y Bioceres (en quiebra) (5 a 8).
- Fuerzas de seguridad: policías de la Ciudad, Santa Fe y Córdoba, PSA y Servicio Penitenciario Federal (5 a 10). Empresarios: Nicolás Caputo, Hugo Sigman y Silvia Gold, Eduardo Costantini y los hermanos Neuss (Edison Energía, Transener) (5 a 9).
- Bancos: ICBC, Credicoop, Banco Ciudad y Supervielle (BBVA ya estaba). Intendentes del conurbano: 15 más (Echeverría, Escobar, Malvinas Argentinas, San Miguel, Almirante Brown, Tigre, Vicente López, José C. Paz, Ezeiza, Florencio Varela, Merlo, San Isidro, San Martín, Morón y Tres de Febrero), cada uno en la ficha de su partido.
- Quedan afuera, sin cargo ni estructura propia hoy: Facundo Manes, Florencio Randazzo y Manuel Adorni.

## 2026-11-19 (l) · Los pendientes de la tanda anterior

- Seis actores más (260 y 418 relaciones): Embajada de Israel (Ahuva Spieler Reshef, credenciales en septiembre de 2026), San Lorenzo (Marcelo Culotta, hasta diciembre de 2027), Independiente (Néstor Grindetti hasta las elecciones del 13 de diciembre), Coto, La Anónima (familia Braun, con la compra de 12 hipermercados de Libertad) y la Iglesia Cristiana Internacional de Jorge Ledesma (Portal del Cielo, Resistencia). ACIERA suma su relación con Milei.
- Sin fuente que lo sostenga, no se cargó un consejo evangélico distinto de ACIERA (la FECEP no tiene presencia pública documentada en 2026).

## 2026-11-19 (k) · Fútbol, barras con condena, diplomacia, bancos, cámaras, seguridad, Iglesia e intendentes

- Actores (`fuente/actores_mas3.py`): 43 nuevos, hasta 254. Fútbol: Claudio Tapia y Pablo Toviggino (la investigación del FBI y la fiscalía de EE.UU. se dice como investigación, sin imputación), Estudiantes (Verón), Racing (Milito), Rosario Central (Belloso), Newell's (Boero), Talleres (Fassi) y Belgrano (Artime). Barras, solo con condena: la facción de Newell's conducida por Los Monos y La 12. Diplomacia: embajadas de Brasil (encargado de negocios desde agosto), Rusia, Reino Unido y España, Delegación de la Unión Europea, Nunciatura, Grupo BID y AmCham. Bancos Santander, BBVA e Hipotecario; Chevron, Tecpetrol, Globant, Ualá, Mirgor y La Serenísima; ADEBA, la Cámara de Comercio y la de la Construcción. Vicejefatura de Gabinete del Interior (el ministerio se eliminó en julio), Policía Bonaerense, Cáritas, curas villeros, Barrios de Pie, la CCC y siete intendentes del conurbano.
- Nombres: la SIDE, las Fuerzas Armadas y el Ministerio de Seguridad suman a quien los conduce (Auguadra, Presti, Monteoliva).
- Sede en un partido: un actor puede tener sede «dep:<código>» (intendentes, clubes de Avellaneda, La Serenísima en General Rodríguez); aparece en la ficha del partido y la sede enlaza al partido.
- Relaciones: 408, todas con fuente; la Fundación Libertad suma sus vínculos con Milei, Macri, Bullrich, Pullaro y La Libertad Avanza.
- Quedan afuera por falta de dato confirmado: Coto, La Anónima, la Embajada de Israel (sin embajador designado), Independiente y San Lorenzo (conducción en transición) y el consejo evangélico más allá de ACIERA.

## 2026-11-19 (j) · Periodistas y streaming

- Once actores de medios, con programa verificado en 2026: Carlos Pagni, Joaquín Morales Solá, Hugo Alconada Mon, Eduardo Feinmann, Luis Majul, Jonatan Viale, Marcelo Longobardi (último programa confirmado, 2024), Gustavo Sylvestre, Olga, Luzu TV y Blender. Relaciones solo con hechos documentados (medio donde trabajan, cruces públicos con el Gobierno, la AFA o colegas, propiedad de Blender y Carajo). 211 actores y 328 relaciones.

## 2026-11-19 (i) · 200 actores, relaciones con fuente, fichas ampliadas y la Antártida

- Actores (`fuente/actores_mas2.py`): 88 nuevos, hasta llegar a 200. Estado nacional (Cancillería, Justicia, Salud, ANSES, INDEC, CNV, ENACOM, AGN, ARSAT, FAdeA, Nucleoeléctrica, Yacyretá, Aerolíneas, INVAP, Banco Provincia), Gendarmería, Prefectura y Policía Federal, Fiscalía de Santa Fe, Rosatti, Lorenzetti y Lijo, UBA y CIN, embajadas de EE.UU. y China, dirigentes (Mayans, Germán Martínez, Ritondo, Pareja, «Lule» Menem, Grabois, Pichetto, La Cámpora, Frente de Izquierda, Fundación Pensar), sindicatos (UOM, ATE, Aceiteros, La Bancaria, UOCRA, UPCN, Sanidad, CTA, CTERA, FreSU, APLA, Comercio, La Fraternidad), agro (Federación Agraria, CRA, Coninagro, Bolsa de Comercio de Rosario), empresas (Telecom, Pluspetrol, Rio Tinto, Vicuña, Southern Energy, Acindar, Molinos, IRSA, BYMA), familias y empresarios (Pérez Companc, Bulgheroni, Galperin, Mindlin, Rocca, Magnetto, Elsztain, Vila-Manzano, Brito, Galicia, Pagani, Urquía, Blaquier), bandas con condena (Fran Riquelme, Delfín Zacarías, Pupito Avalle, Los Picudos), Boca y River, Madres, Chequeado, CIPPEC, Poder Ciudadano, Página/12, Cadena 3 y La Capital.
- Relaciones: de 125 a 305, todas con fuente. La relación de cada gobernador con la Nación, con Provincias Unidas y con su partido sale de `fuente/alineamiento.py`. Ahora puede haber más de una relación por par si son de distinto tipo.
- Fichas: párrafo ampliado («txt», en `TEXTOS`) para 40 actores núcleo; la ficha suma de quién depende el actor, sus puntos de fricción, los departamentos donde pesa y los actores con sede en la misma ciudad; las relaciones se ordenan por intensidad.
- Fricción: «Antártida: tres reclamos superpuestos» (Argentina 25°–74° O, Reino Unido 20°–80° O, Chile 53°–90° O), con diagrama de los sectores en su ficha y marca en el recuadro antártico del mapa. Los actores nuevos se sumaron a Malvinas, la Milla 201, la hidrovía, Rosario, la reforma laboral, Acindar, el litio y Aguas Blancas (19 puntos).

## 2026-11-19 (h) · Más actores, más fricción, selector de capas e influencias más claras

- Actores (`fuente/actores_mas.py`): 41 nuevos por categoría: dirigentes políticos (Villarruel, Bullrich, Martín Menem, Macri, Massa, Máximo Kirchner, Provincias Unidas, Las Fuerzas del Cielo), ministerios de Desregulación y Capital Humano, empresas y grupos (Vista, Aluar, Werthein, Galicia, Macro, COFCO, Cargill, Ledesma), bandas criminales con condena (Alvarado, Funes), Justicia (Procuración, Consejo de la Magistratura, Casación, juzgado electoral), religiosos (Arzobispado de Buenos Aires, DAIA, AMIA, ACIERA), organizaciones sociales y ONG (CELS, Abuelas, Fundación Libertad, Fundación Mediterránea, Movimiento Evita, Polo Obrero) y medios y periodistas (Grupo América, La Nación, Infobae, C5N, Perfil, Neura, El Destape). 112 actores y 125 relaciones. Página Actores con filtro por categoría y buscador.
- Fricción: pesca ilegal en la Milla 201, Estrecho de Magallanes y la frontera austral con Chile, conflicto territorial mapuche en Villa Mascardi y Lago Escondido (18 puntos).
- Influencias: el país ahora mide el comercio por exportaciones e importaciones (vale el mayor puntaje), así China, primer origen de las importaciones, puntúa 2. Cuadro rediseñado: una fila por potencia con total, cinco canales con nombre y los datos y fuentes de cada potencia al tocar la fila. Se aclara que en las provincias el INDEC solo publica los destinos principales.
- Mapa: selector «Ver en el mapa» en lugar de botones con desplazamiento lateral; selector de potencia y de indicador económico.

## 2026-11-19 (g) · Pendientes y mejoras: intendentes, censo, departamentos, actores locales y más fricción

- Intendentes: 39 confirmados con fuente de 2026 o reciente (92 en total con «V»); nuevos Paso de los Libres (Miguel Arias) y Perito Moreno (Matías Trepo); se suman Calingasta, Susques (comisión municipal; municipio desde junio de 2026) y Aguas Blancas (intervenida, a confirmar). Quedan cuatro «a confirmar» (Villa Mercedes, Orán, Salvador Mazza, Aguas Blancas) y dos sin dato (Timbúes, San Antonio de los Cobres).
- Censo 2022 de localidades: Susques (1.374) y Calingasta (2.722) dejan la proyección. San Antonio de los Cobres, Antofagasta de la Sierra, San José de Jáchal y Salvador Mazza siguen proyectadas: el INDEC no publica la localidad o no se encontró el dato.
- Fichas de departamento (`fuente/departamentos.py`): 18 partidos y departamentos relevantes (La Matanza, Lomas de Zamora, Quilmes, Lanús, Avellaneda, Almirante Brown, Florencio Varela, Ezeiza, Merlo, Moreno, San Martín, Tres de Febrero, Tigre, Pilar, Rosario, San Lorenzo, Confluencia y Añelo), con cabecera, quién gobierna (incluidos los interinatos de Quilmes, Almirante Brown y Avellaneda), actividad, actores y fricción, con fuentes.
- Actores locales: Sindicato de Petroleros Privados (Neuquén), aceiteros de San Lorenzo (SOEA), UOM Villa Constitución, SMATA Córdoba, Gas y Petróleo del Neuquén y JEMSE (Jujuy). 71 actores y 82 relaciones.
- Fricción: cinco puntos nuevos con cronología y fuentes: puerto de Dock Sud, Andalgalá y el proyecto MARA, paros aceiteros en el Gran Rosario, salarios y tarifas en Vaca Muerta y Acindar en Villa Constitución (14 en total). No se sumaron zonas liberadas: ninguna nueva tiene fuente oficial.
- Validador: ahora frena de verdad ante fricción sin fuente (antes avisaba después de cerrar) y revisa las fichas de departamento.

## 2026-11-19 (f) · Paso 5: actores locales, fricción y zonas liberadas

- Cierre del paso 4: 93 ciudades con intendente (51 confirmados con fuente de 2026, 42 «a confirmar»). Nuevos confirmados: Córdoba, Santiago del Estero (Benavente), Puerto Madryn, Bariloche, Villa María, Antofagasta de la Sierra, La Banda, Libertador General San Martín, La Quiaca y Puerto Piray; Salvador Mazza, a confirmar. Siguen sin dato Timbúes, Susques, San Antonio de los Cobres, Calingasta y Aguas Blancas (intervenido).
- Actores provinciales y municipales (`fuente/actores_provinciales.py`): los gobiernos de las otras 20 jurisdicciones, con plantilla documentada y relación con la Nación según su alineamiento; Gerardo Zamora; los intendentes de Rosario y Córdoba. 65 actores y 74 relaciones.
- Puntos de fricción (`fuente/friccion.py`): Malvinas, estación china de Neuquén, hidrovía, Base Naval Integrada de Ushuaia, violencia narco en Rosario, Triple Frontera, litio en la Puna, CGT frente a la reforma laboral y frontera Aguas Blancas–Bermejo, con intensidad, actores, potencias, cronología y fuentes.
- Zonas liberadas: solo las documentadas por un organismo oficial; por ahora, la ribera del Bermejo en Aguas Blancas, con su estado actual.
- Sitio: capas Fricción y Zonas liberadas; página Fricción (`#friccion`) y ficha de cada punto (`#f-<id>`); fricción en las fichas de provincia y ciudad. Validador ampliado.

## 2026-11-19 (e) · Paso 4: fichas de ciudades

- Quién gobierna (`fuente/ciudades_fichas.py`): intendente de 89 ciudades. Las capitales y los partidos bonaerenses, confirmados con fuentes de 2026 (incluidos los interinatos de Mar del Plata, San Nicolás y Junín); el resto, tomado de Wikipedia y marcado «a confirmar». Nueve localidades siguen sin dato.
- Quién manda en las ciudades de empresa (General Deheza, Arroyito, Villa Constitución, Zárate, Fiambalá, Antofagasta de la Sierra y otras).
- Influencias mundiales propias de 13 ciudades, por las empresas y proyectos con sede en ellas (Toyota en Zárate, Ford en Pacheco, COFCO y Dreyfus en Timbúes, Zijin en Fiambalá, Rio Tinto en el Hombre Muerto, la ESA en Malargüe, la estación china, entre otras), con fuente.
- Conflictos documentados: Rosario, Fiambalá, Jáchal y Gualeguaychú.
- Población: las seis localidades con último dato de 2001 o 2010 muestran una proyección propia a 2026 con el crecimiento del departamento (INDEC), marcada como proyección. Puerto Piray y Fiambalá pasan al Censo 2022.
- Sitio: ficha de ciudad con quién gobierna, influencias y conflictos; columna de intendente en la tabla de Ciudades.

## 2026-11-19 (d) · Paso 3: actores núcleo nacionales

- 42 actores nacionales (`fuente/actores.py`) medidos en los 21 ejes con la fórmula del mapa global (`fuente/ejes.py`, `scripts/puntaje.py`): conducción del Ejecutivo, Economía, BCRA, ARCA, Banco Nación, SIDE, Fuerzas Armadas, fuerzas federales, Corte, Comodoro Py, Congreso, los cuatro gobiernos provinciales de mayor peso nacional, partidos, Cristina Fernández de Kirchner, grandes grupos, cámaras empresarias, CGT, Camioneros, UTEP, Iglesia, AFA y Los Monos. Como en el mapa global, el Estado no figura como bloque formal sino a través de quienes ejercen el poder.
- Cada actor con ficha (qué es, quién manda), fuentes, puntaje de poder, poder oculto, autonomía, alcance y dependencias; acción fuera de la ley solo con condena judicial (causa Vialidad, Los Monos).
- 48 relaciones con fuente, incluidas las que cruzan con actores del mapa global (FMI, Tesoro de EE.UU., Banco Popular de China, Casa Blanca, CIA, Santa Sede, FIFA).
- Sitio: página Actores con ranking, filtro por tipo, red de relaciones y método; ficha de cada actor (`#a-<id>`); capa Actores en el mapa; actores con sede en las fichas de provincia y ciudad. Validador ampliado. Vista previa para redes regenerada.
- Cabos sueltos: fuente para las 67 ciudades que no la tenían; Junín y Goya vuelven por decisión de Franco (excepción al umbral de 100.000 habitantes, registrada en `fuente/ciudades.py`); población de Timbúes (5.406), La Quiaca (22.078), Salvador Mazza (2010) y Jáchal (2010).

## 2026-11-19 (c) · Población de ciudades y estación china

- Población de cada ciudad (`fuente/poblacion_ciudades.py`): la del aglomerado urbano del INDEC cuando la ciudad forma parte de uno (Censo 2022, con el dato de 2010), y la de la localidad sola para las ciudades chicas, con el año del dato (2022, 2010, 2001 o estimación). Cuando un aglomerado une varias localidades (Neuquén-Plottier-Cipolletti, Gran Rosario, Santiago del Estero-La Banda y otros), la cifra es la del conjunto. Faltan Timbúes y Salvador Mazza.
- El criterio «más de 100.000 habitantes» se mide sobre el aglomerado y el validador lo controla. Siete ciudades no llegaban: Puerto Madryn, Gualeguaychú, Venado Tuerto, Orán, Río Grande, Oberá y Sáenz Peña siguen por otro motivo (empresa o cluster, puerto o frontera); Junín y Goya, que solo entraban por población, salen del mapa. Quedan 97 ciudades.
- Estación de Espacio Lejano de China: ubicada en la Pampa de Pilmatué, paraje Quintuco, al norte de Bajada del Agrio (departamento Loncopué, −38,1914; −70,1495). Reemplaza el punto provisorio en Bajada del Agrio.

## 2026-11-19 (b) · Paso 2: las 24 provincias

- Población del Censo 2022 (INDEC, resultados definitivos) por provincia y por departamento: 45.892.285 habitantes. `fuente/poblacion.py` se genera con `scripts/importar_censo.py`.
- Economía y recursos (`fuente/economia.py`): exportaciones, destinos y rubro principal de cada provincia (INDEC, origen provincial de las exportaciones, primer semestre de 2026) y recursos propios sobre el total de ingresos (ASAP, 2025; La Pampa sin datos).
- Quién manda de verdad y alineamiento con la Nación (`fuente/alineamiento.py`): 5 aliados, 10 dialoguistas, 3 independientes y 6 opositores al 19/11/2026, con el grupo que gobierna, desde cuándo y fuentes. Misiones: ruptura de Passalacqua con Carlos Rovira en 2026.
- Influencias mundiales (`fuente/influencias.py`): 11 potencias en cinco canales, con fuente. El comercio se calcula con los destinos de exportación; inversión, deuda, presencia e influencia política se cargan dato por dato. Potencia dominante por provincia, con empates marcados.
- Mapa: capas de alineamiento, influencias (dominante o una potencia) y economía (exportaciones o recursos propios). Fichas de provincia, departamento y ciudad con población; tabla de Provincias ampliada.
- Validador: controla población, alineamiento, exportaciones y fuentes de cada influencia.

## 2026-11-19 · Paso 1: esqueleto

- Mapa de las 24 jurisdicciones con la cartografía del IGN (vía Georef): zoom de país a provincia, departamento (528 departamentos, partidos y comunas) y ciudad, con rutas propias (`#prov-`, `#d-`, `#c-`). Malvinas en el mapa principal y la Antártida Argentina en un recuadro.
- 99 ciudades ubicadas con Georef, cada una con su motivo: capitales, ciudades grandes, sedes de empresas y clusters aunque sean chicas (General Deheza, Armstrong, Las Parejas, Arroyito, Sunchales y otras), puertos, energía, minería, frontera y defensa. Filtrables por motivo en el mapa.
- Gobernadores al 19 de noviembre de 2026 (Corrientes: Juan Pablo Valdés y Santiago del Estero: Elías Suárez, desde diciembre de 2025).
- Escritorio: panel lateral de la misma altura que el mapa con lo principal y los bloques de detalle debajo, a lo ancho.
- Símbolo propio (silueta de la Argentina dentro del círculo del mapa global) e imagen de vista previa para WhatsApp y X.
- Pendientes: población del Censo 2022 de las ciudades grandes, fuentes de cada ciudad y ubicación exacta de la estación espacial china de Neuquén.
