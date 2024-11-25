# Entrega Semana 7 ‐ Data Validation

## Generación de los datos

Para generar los datos se utilizaron esquemas definidos por nosotros en el objeto Scenario. Cada uno de estos escenarios tiene un título, un oráculo (respuesta esperada), el modelo o página que se va a testear y un conjunto de reglas que se aplican a los campos de los formularios. 

```javascript
    emptyAllFields: {
        title: "Empty All Fields",
        oracle: false,
        data: {
            name: { omit: true },
            email: { omit: true },
            notes: { omit: true },
            labels: { omit: true },
        },
        model: 'member',
    },
```

Este esquema por ejemplo, indica que se va a probar un formulario de miembros donde no se va a ingresar ningún dato. El oráculo es falso, ya que se espera que el sistema rechace el formulario.

## Como se genera un dato a partir de un esquema

```javascript
export function getData({ pool, identifier }: { pool: DataPoolType, identifier: string }): Member | Staff | Tag {
    ...
    switch (pool) {
        ...
        case 'random':
            if (config.model === 'member') {
                data = {
                    name: generateName(config.data.name || { once: true }),
                    email: generateEmail(config.data.email || { once: true }),
                    notes: generateNotes(config.data.notes || { once: true }),
                    labels: generateLabels(config.data.labels || { omit: true }),
                } as Member
            }
            ...
            break;
        default:
            throw new Error('Unknown pool');
    }
    ...
}
```

Para la legibilidad resumimos la función con un solo ejemplo. Como podemos ver en el código, se generan los datos dependiendo del pool que se haya definido. En este caso, si el pool es random, se generan los datos con la librería faker.

```javascript
function generateName(options: FieldOption): string {
    let name = '';
    if (options.kind === 'emoji') {
        return '😀';
    } else {
        let generator = () => faker.person.firstName();
        name = stringGenerator({
            ...options,
            generator,
        });
    }

    return name;
}
```

En el caso de los nombres, se generan nombres aleatorios con la librería faker. Si se define que el campo es de tipo emoji, se retorna un emoji específico.

## Funcionamiento del sistema

En el archivo [data.spec.ts](https://github.com/AlejandroBlanco2001/GhostE2E/blob/main/e2e-playwright/tests/data.spec.ts) se encuentra la ejecución de los escenarios. Se recorre el objeto Scenarios definido en [dataGenerator.ts](https://github.com/AlejandroBlanco2001/GhostE2E/blob/main/e2e-playwright/util/dataGenerator.ts) y se ejecuta un test por cada uno de los escenarios.

```javascript
    Object.entries(Scenarios).forEach(([identifier, scenario], index) => {
    const pool = getNextDataPool();
    const cookie: Cookie = { scenarios: [scenario], pool };

    test(nameDataScenario(cookie, index + 1), async ({ page }, testinfo) => {
        const config: ScenarioTestConfig = { page, testinfo, identifier, scenario };
        await runScenario(config, cookie);
        scenariosRun.push(cookie);
    });
    });

```

Cada test se ejecuta en una nueva página de Playwright, y se le pasa un objeto de configuración que contiene el escenario a ejecutar y el pool de datos a utilizar. 

```javascript
    async function executeScenario(config: ScenarioTestConfig, cookie: Cookie): Promise<boolean> {
        const { page, testinfo, identifier, scenario } = config;
        const { oracle, model } = scenario;

        // Generate data for the scenario
        const data = getData({ identifier, pool: cookie.pool });

        if (model === 'member') {
        const membersPage = new MembersPage(page, testinfo);
        return await membersPage.createMemberDataValidation(data);

        } else if (model === 'staff') {
        const staffPage = new StaffPage(page, testinfo);
        await staffPage.open();
        let result = await staffPage.editStaff(data);

        // Retry once if save fails to avoid weird bug
        if (result === 2) result = await staffPage.editStaff(data);

        if (result === 2) throw new Error('Failed to save staff data');
        return result === 1;

        } else if (model === 'tag') {
        const tagPage = new TagPage(page, testinfo);
        await tagPage.open();
        return await tagPage.createTag(data);

        } else {
        throw new Error(`Unknown model: ${model}`);
        }
    }
```

La función [getData](https://github.com/AlejandroBlanco2001/GhostE2E/blob/05732e167b787726334d4ba781d14f3e52652d06/e2e-playwright/util/dataGenerator.ts#L713) se encarga de obtener los datos dependiendo del pool que se haya definido.

## Pools de datos

Los pools de datos son los siguientes:

### Apriori

Los datos apriori son datos que se generan antes de la ejecución de los tests. Para esto se ejecuta el comando `npm run generate-pool` que genera un archivo [apriori.json](https://github.com/AlejandroBlanco2001/GhostE2E/blob/main/apriori.json) con los datos generados.

Este archivo se genera con un seed específico siempre, para que los datos sean consistentes entre ejecuciones.

```javascript
    // Al llamarlo con node run generate-pool
    if (require.main === module) {
        generatePool(true, 23);
    }

    export function generatePool(write: boolean = true, seed?: number): DataPool {
        ...
    }
```

La función generatePool se valdrá de la función `getData()` para generar los datos.

```javascript
export function generatePool(write: boolean = true, seed?: number): DataPool {
    if (seed) {
        faker.seed(seed);
    }
    let pool: DataPool = {};
    Object.entries(Scenarios).forEach(([identifier, _]) => {

        let scenarioData: Array<Staff | Member> = [];
        for (let i = 0; i < DATA_POOL_GEN_PER_SCENARIO; i++) {
            scenarioData.push(getData({ pool: 'random', identifier: identifier }));
        }
        pool[identifier] = scenarioData;
    });

    if (write) {
        writeFileSync(APRIORI_FILE, JSON.stringify(pool, null, 2));
    }
    return pool;
}
```

Se genera un JSON con subconjuntos de datos, del tamaño definido por la constante `DATA_POOL_GEN_PER_SCENARIO`.

```javascript
    const DATA_POOL_GEN_PER_SCENARIO = 100;
```

Al momento de la ejecución, se selecciona un dato random de ese subconjunto del escenario para ejecutar el test.

### Dynamic

Los datos dinámicos son generados durante la ejecución de los tests. Para esto se llama a la misma función que se utiliza para generar los datos apriori, pero en este caso no definos un seed ni un archivo de salida.

```javascript
    DynamicPool = generatePool(false);
```

### Random

Los datos aleatorios son generados por la librería faker. Se generan en el momento de la ejecución de los tests.

## Escenarios

Los siguientes son los escenarios de prueba solicitados

### Glosario:
- **Pool:** Tipo de estrategia de generación de datos
  - **apriori:** Datos generados antes de la ejecución
  - **dynamic:** Datos generados durante la ejecución 
  - **random:** Datos generados aleatoriamente (faker)

- **Member:** Formulario de creación de miembros
- **Staff:** Formulario de creación de perfil de administrador
- **Tag:** Formulario de creación de etiquetas
- **(+ | -)** Se refiere a la respuesta esperada del sistema (Que el sistema acepte o rechace el dato)
- **[BUG]** Se refiere a un comportamiento inesperado del sistema (incidencias)
- **Frontier:** Se refiere al límite de un campo

| #   | Tool       | Pool    | Name                                         | Issue                                                              |
| --- | ---------- | ------- | -------------------------------------------- | ------------------------------------------------------------------ |
| 1   | Playwright | dynamic | Member: Empty All Fields (-)                 |                                                                    |
| 2   | Playwright | random  | Member: Empty Name (+)                       |                                                                    |
| 3   | Playwright | apriori | Member: Long Name (+)                        |                                                                    |
| 4   | Playwright | dynamic | Member: Max Name (+)                         |                                                                    |
| 5   | Playwright | random  | Member: Over Max Name (-)                    |                                                                    |
| 6   | Playwright | apriori | Member: Short Name (+)                       |                                                                    |
| 7   | Playwright | dynamic | Member: Emoji Name (+)                       |                                                                    |
| 8   | Playwright | random  | Member: Empty Email (-)                      |                                                                    |
| 9   | Playwright | apriori | Member: Normal Email (+)                     |                                                                    |
| 10  | Playwright | dynamic | Member: [BUG] Long Email (-)                 | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/18) |
| 11  | Playwright | random  | Member: Invalid Email (-)                    |                                                                    |
| 12  | Playwright | apriori | Member: No Top Level Domain Email (-)        |                                                                    |
| 13  | Playwright | dynamic | Member: Emoji Email (-)                      |                                                                    |
| 14  | Playwright | random  | Member: [BUG] Valid Emoji Email (+)          | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/19) |
| 15  | Playwright | apriori | Member: Consecutive Dots Email (-)           |                                                                    |
| 16  | Playwright | dynamic | Member: First Dot Email (-)                  |                                                                    |
| 17  | Playwright | random  | Member: Last Dot Email (-)                   |                                                                    |
| 18  | Playwright | apriori | Member: [BUG] IP Email (-)                   | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/20) |
| 19  | Playwright | dynamic | Member: [BUG] IPv6 Email (-)                 | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/21) |
| 20  | Playwright | random  | Member: Quoted Starting Dot Email (+)        |                                                                    |
| 21  | Playwright | apriori | Member: Quoted Ending Dot Email (+)          |                                                                    |
| 22  | Playwright | dynamic | Member: Quoted Consecutive Dots Email (+)    |                                                                    |
| 23  | Playwright | random  | Member: Quoted Banned Chars Email (+)        |                                                                    |
| 24  | Playwright | apriori | Member: Quoted Whitespace Email (+)          |                                                                    |
| 25  | Playwright | dynamic | Member: Normal Notes (+)                     |                                                                    |
| 26  | Playwright | random  | Member: Empty Notes (+)                      |                                                                    |
| 27  | Playwright | apriori | Member: Long Notes (-)                       |                                                                    |
| 28  | Playwright | dynamic | Member: Note Less Than the limit (499) (+)   |                                                                    |
| 29  | Playwright | random  | Member: Note Limit (500) (+)                 |                                                                    |
| 30  | Playwright | apriori | Member: Note Above Limit (501) (-)           |                                                                    |
| 31  | Playwright | dynamic | Member: Label (+)                            |                                                                    |
| 32  | Playwright | random  | Member: Empty Label (+)                      |                                                                    |
| 33  | Playwright | apriori | Member: Long Label at Limit (191) (+)        |                                                                    |
| 34  | Playwright | dynamic | Member: Long Label Over Limit (192) (-)      |                                                                    |
| 35  | Playwright | random  | Member: Many Labels (+)                      |                                                                    |
| 36  | Playwright | apriori | Staff: Empty Name (-)                        |                                                                    |
| 37  | Playwright | dynamic | Staff: Long Name (+)                         |                                                                    |
| 38  | Playwright | random  | Staff: Max Name (+)                          |                                                                    |
| 39  | Playwright | apriori | Staff: Over Max Name [truncated] (+)         |                                                                    |
| 40  | Playwright | dynamic | Staff: Short Name (+)                        |                                                                    |
| 41  | Playwright | random  | Staff: Emoji Name (+)                        |                                                                    |
| 42  | Playwright | apriori | Staff: Empty Email (-)                       |                                                                    |
| 43  | Playwright | dynamic | Staff: Invalid Email (-)                     |                                                                    |
| 44  | Playwright | random  | Staff: No Top Level Domain Email (-)         |                                                                    |
| 45  | Playwright | apriori | Staff: Emoji Email (-)                       |                                                                    |
| 46  | Playwright | dynamic | Staff: Consecutive Dots Email (-)            |                                                                    |
| 47  | Playwright | random  | Staff: First Dot Email (-)                   |                                                                    |
| 48  | Playwright | apriori | Staff: Last Dot Email (-)                    |                                                                    |
| 49  | Playwright | dynamic | Staff: [BUG] IP Email (-)                    | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/22) |
| 50  | Playwright | random  | Staff: [BUG] IPv6 Email (-)                  | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/23) |
| 51  | Playwright | apriori | Staff: Normal Bio (+)                        |                                                                    |
| 52  | Playwright | dynamic | Staff: Empty Bio (+)                         |                                                                    |
| 53  | Playwright | random  | Staff: Bio Less Than the limit (199) (+)     |                                                                    |
| 54  | Playwright | apriori | Staff: Bio Limit (200) (+)                   |                                                                    |
| 55  | Playwright | dynamic | Staff: Bio Above Limit (201) (-)             |                                                                    |
| 56  | Playwright | random  | Staff: Normal Website (+)                    |                                                                    |
| 57  | Playwright | apriori | Staff: Empty Website (+)                     |                                                                    |
| 58  | Playwright | dynamic | Staff: Invalid Website (-)                   |                                                                    |
| 59  | Playwright | random  | Staff: No Top Level Domain Website (-)       |                                                                    |
| 60  | Playwright | apriori | Staff: Website Near Frontier (+)             |                                                                    |
| 61  | Playwright | dynamic | Staff: Website Frontier (+)                  |                                                                    |
| 62  | Playwright | random  | Staff: [BUG] Website Over Frontier (+)       | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/24) |
| 63  | Playwright | apriori | Staff: Normal Twitter (+)                    |                                                                    |
| 64  | Playwright | dynamic | Staff: Empty Twitter (+)                     |                                                                    |
| 65  | Playwright | random  | Staff: Short Twitter (+)                     |                                                                    |
| 66  | Playwright | apriori | Staff: Twitter Near Frontier (14) (+)        |                                                                    |
| 67  | Playwright | dynamic | Staff: Twitter Frontier (15) (+)             |                                                                    |
| 68  | Playwright | random  | Staff: [BUG] Twitter Over Frontier (16) (+)  | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/25) |
| 69  | Playwright | apriori | Staff: Normal Facebook (+)                   |                                                                    |
| 70  | Playwright | dynamic | Staff: Empty Facebook (+)                    |                                                                    |
| 71  | Playwright | random  | Staff: [BUG] Facebook Over Frontier (50) (+) | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/26) |
| 72  | Playwright | apriori | Tag: Normal Tag (+)                          |                                                                    |
| 73  | Playwright | dynamic | Tag: No Name Tag (-)                         |                                                                    |
| 74  | Playwright | random  | Tag: Long Name Tag (+)                       |                                                                    |
| 75  | Playwright | apriori | Tag: Name Near Frontier - 1 (189) (+)        |                                                                    |
| 76  | Playwright | dynamic | Tag: Name Near Frontier (190) (+)            |                                                                    |
| 77  | Playwright | random  | Tag: Name Frontier (191) (+)                 |                                                                    |
| 78  | Playwright | apriori | Tag: Name Over Frontier (192) (-)            |                                                                    |
| 79  | Playwright | dynamic | Tag: Only Name Tag (+)                       |                                                                    |
| 80  | Playwright | random  | Tag: Color with $ Tag (-)                    |                                                                    |
| 81  | Playwright | apriori | Tag: Color with No # Tag (+)                 |                                                                    |
| 82  | Playwright | dynamic | Tag: Color with # Tag (-)                    |                                                                    |
| 83  | Playwright | random  | Tag: [BUG] Three Digit Color Tag (-)         | [Issue](https://github.com/AlejandroBlanco2001/GhostE2E/issues/27) |
| 84  | Playwright | apriori | Tag: Empty Color Tag (+)                     |                                                                    |
| 85  | Playwright | dynamic | Tag: Invalid Color Tag (-)                   |                                                                    |
| 86  | Playwright | random  | Tag: Normal Description Tag (+)              |                                                                    |
| 87  | Playwright | apriori | Tag: Empty Description Tag (+)               |                                                                    |
| 88  | Playwright | dynamic | Tag: Description Near Limit - 1 (498) (+)    |                                                                    |
| 89  | Playwright | random  | Tag: Description Near Limit (499) (+)        |                                                                    |
| 90  | Playwright | apriori | Tag: Description Limit (500) (+)             |                                                                    |
| 91  | Playwright | dynamic | Tag: Description Over Limit (501) (-)        |                                                                    |
| 92  | Playwright | random  | Tag: Normal Slug Tag (+)                     |                                                                    |
| 93  | Playwright | apriori | Tag: Empty Slug Tag (+)                      |                                                                    |
| 94  | Playwright | dynamic | Tag: Long Slug Tag (+)                       |                                                                    |
| 95  | Playwright | random  | Tag: Slug Near Frontier - 1 (189) (+)        |                                                                    |
| 96  | Playwright | apriori | Tag: Slug Near Frontier (190) (+)            |                                                                    |
| 97  | Playwright | dynamic | Tag: Slug Frontier (191) (+)                 |                                                                    |
| 98  | Playwright | random  | Tag: Slug Over Frontier (192) (-)            |                                                                    |


### Escenarios en Playwright de la semana 5 ajustados para pool de datos random

Los escenarios en Playwiright de la semana 5 fueron adaptados a una estrategia de generación de datos aleatorios como se muestra en la siguiente descripción:

 | # | Herramienta | Pool | Nombre | Descripción Datos Generados Aleatoriamente | 
 | --|-------------|------|--------|--------------------------------------------|
 | 99 | Playwright | Random | EP001 Given no page created, When I create a page, Then the page list should be updated with the new Page | Nombre de la página y párrafo de prueba de la página a crear | 
 | 100 | Playwright | Random | EP002 Given the no page created, When I create 2 pages, Then the page list should be sorted by creation time | Ambas páginas se crean con nombres y datos generados aleatoreamente | 
 | 101 | Playwright | Random | EP003 Given no members exist, When I create a member, Then the dashboard should show 1 member | Nombre, email y notas del nuevo miembro | 
 | 102 | Playwright | Random | EP004 Given no post exists, When I create a new post, Then the post table should show 1 result | Título y contenido del post | 
 | 103 | Playwright | Random | EP005 Given the dashboard is accessed, When I create a member, Then the activity log should contain a 'Created manually' action | Nombre, email y notas del nuevo miembro | 
 | 104 | Playwright | Random | EP006 Create member | Nombre, email y notas del nuevo miembro | 
 | 105 | Playwright | Random | EP007 Create member with same name | Nombre, email y notas de los nuevos miembros (el nombre se deja igual para ambos, por el propósito del test) | 
 | 106 | Playwright | Random | EP008 Create member without name | Email y notas del nuevo miembro (se deja sin nombre, por el proposito del test) | 
 | 107 | Playwright | Random | EP009 Create member with invalid email | Nombre y notas del nuevo miembro (se deja sin email, por el propósito del test) | 
 | 108 | Playwright | Random | EP010 Edit member | Nombre, email y notas del nuevo miembro para su creación inicial y también para modificación despues de editar el miembro | 
 | 109 | Playwright | Random | EP011 Edit member with duplicate email | Nombre, email y notas del nuevo miembro | 
 | 110 | Playwright | Random | EP012 Edit member with invalid email | Nombre, email y notas del nuevo miembro para su creación inicial | 
 | 111 | Playwright | Random | EP013 Check new page are created | Nombre de la página y párrafo de prueba de la página a crear | 
 | 112 | Playwright | Random | EP014 Check new page is visible in Pages Editor | Nombre de la página y párrafo de prueba de la página a crear | 
 | 113 | Playwright | Random | EP015 Check new page is visible in edition mode | Nombre de la página y párrafo de prueba de la página a crear | 
 | 114 | Playwright | Random | EP016 - Verify create new @Tag | Nombre del nuevo Tag | 
 | 115 | Playwright | Random | EP017 - Verify @Tag should have a name | Nombre y descripción del nuevo Tag | 
 | 116 | Playwright | Random | EP018 - Verify tag description limit | Nombre y descripción (se genera extensa, por el propósito del test) | 
 | 117 | Playwright | Random | EP019 - Verify tag slug limit | Nombre, descripción y Slug (se genera extenso, por el propósito del test) | 
 | 118 | Playwright | Random | EP020 - Verify internal tag creation | Nombre del nuevo Tag | 


### Escenarios en Kraken de la semana 5 ajustados para pool de datos random

Los escenarios en Kraken de la semana 5 fueron adaptados a una estrategia de generación de datos aleatorios, como se muestra a continuación:



| #   | Tool       | Pool   | Nombre                                           | Descripción Datos Generados Aleatoriamente |
| --- | ---------- | ------ | ---------------------------------------------- | ----- |
|119|Kraken|Random|Create a new page and find it in editor|Nombre de la página y párrafo de prueba de la página a crear|
|120|Kraken|Random|Create and edit a new page|Nombre de la página y párrafo de prueba de la página a crear|
|121|Kraken|Random|Open a page to edit|Nombre de la página y párrafo de prueba de la página a crear|
|122|Kraken|Random|Show dashboard with 1 member|Nombre, email y notas del nuevo miembro|
|123|Kraken|Random|Show dashboard with manual action|Nombre, email y notas del nuevo miembro|
|124|Kraken|Random|VRT Create memver invalid email|Nombre y notas del nuevo miembro|
|125|Kraken|Random|VRT Create member with same name|Nombre, email y notas de los nuevos miembros (el nombre se deja igual para ambos, por el propósito del test)|
|126|Kraken|Random|VRT Create member without name|Email y notas del nuevo miembro (se deja sin nombre, por el proposito del test)|
|127|Kraken|Random|VRT Create member|Nombre, email y notas del nuevo miembro|
|128|Kraken|Random|VRT create_tag_with_invalid_description|Nombre y descripción (se genera extensa, por el propósito del test)|
|129|Kraken|Random|VRT create_tag_with_invalid_slug|Nombre, descripción y Slug (se genera extenso, por el propósito del test)|
|130|Kraken|Random|VRT create_tag_without_name|Descripción del tag|
|131|Kraken|Random|VRT create_valid_internal_tag|Nombre del nuevo Tag|
|132|Kraken|Random|VRT create_valid_tag|Nombre del nuevo Tag|
|133|Kraken|Random|VRT Edit member invalid email|Nombre y notas del nuevo miembro (se deja sin email, por el propósito del test)|
|134|Kraken|Random|VRT Edit member with duplicate email|Nombre, email y notas del nuevo miembro|
|135|Kraken|Random|VRT Edit member|Nombre, email y notas del nuevo miembro para su creación inicial y también para modificación despues de editar el miembro|


