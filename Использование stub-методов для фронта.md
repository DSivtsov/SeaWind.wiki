# Использование stub-методов для фронта

Документ описывает, как использовать `stubApiRequest.ts` для разработки и проверки UI без поднятого API.

* * *

Цель
----

Обеспечить:

*   тестирование `loading`
*   тестирование `error`
*   тестирование `not found`
*   проверку корректности DTO

Без реального HTTP-запроса.

* * *

Базовый пример
--------------

```ts
const demoExerciseData: DemoOpt = { delay: 1000, forceError: null };
// forceError = "DEMO_FORCED_ERROR"

export async function getExerciseData(
    courseId: string,
    exerciseId: string,
    token: string,
    signal?: AbortSignal
): Promise<CourseExerciseDto> {

    void token;
    void signal;

    await demoFunction(demoExerciseData);

    if (
        courseId !== "csharp-basic" ||
        exerciseId !== "60659bf0-0b5a-11f1-b4ac-0800200c9a66"
    ) {
        throw httpError("http", "NotFoundError", 404);
    }

    return Exercises[1];
}

export type CourseExerciseDto = {
    id: string;
    orderNo: number;
    title: string;
    shortDescription?: string;
};
```

* * *

Правила использования
---------------------

### 1\. Управление состояниями через `DemoOpt`

```ts
const demoExerciseData: DemoOpt = {
    delay: number,
    forceError: string | null
};
```

Используется внутри метода:

```ts
await demoFunction(demoExerciseData);
```

Это единственная точка управления режимом запроса.

* * *

Проверка состояний UI
---------------------

### Loading

```ts
{ delay: 1500, forceError: null }
```

UI должен отобразить loading-состояние.

* * *

### Error

```ts
{ delay: 500, forceError: "DEMO_FORCED_ERROR" }
```

UI должен отобразить error-экран.

* * *

### NotFound

Передать некорректный `courseId` или `exerciseId`.

Метод выбрасывает:

```ts
httpError("http", "NotFoundError", 404)
```

UI должен отобразить 404 / fail-состояние.

* * *

### Ready (happy path)

```ts
{ delay: 0, forceError: null }
```

Метод возвращает корректный `CourseExerciseDto`.

* * *

Контракт
--------

Stub обязан возвращать **тот же DTO**, что и реальный API.
Фронт не должен знать, используется stub или backend.

* * *

Ограничения
-----------

*   `token` и `signal` временно игнорируются.
*   Логика авторизации не проверяется.
*   Данные фиксированы.

* * *

Назначение
----------

Stub используется:

*   на этапе разработки страницы
*   при отсутствии готового backend
*   для воспроизведения ошибок
*   для тестирования PageShell состояний

После подключения API stub удаляется или заменяется реальным запросом без изменения UI-кода.

