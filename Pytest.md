В этом документе я постарался как можно точнее сформулировать моё отношение к тестам. В примерах всегда верная структура, но написанные строки и ситуции выдуманные.


## Уровни тестов

Далее перечислены уровни, на которых должны быть тесты. У каждого уровня свои особенности.

### Тесты API

Тесты API должны быть написаны на каждый эндпоинт, думайте о них как о контракте с фронтендом. Эти тесты лежат в папках `tests/api/`. Такие тесты должны тестировать: 

1. Наличие урла
2. Формат данных на входе
3. Формат ответа на выходе

```python
def test_retrieve_product(as_user, product):
    response = as_user.get(f"/api/v1/products/{product.id}")

    response_json = response.json()
    assert response_json["data"]["title"] == "Big Mac"
```
4) Вызов процессора под капотом
```python
def test_create_product_call_product_creator(as_user, mocker):
    product_creator_init = mocker.spy(ProductCreator, "__init__")

    as_user.post(
        "/api/v1/products",
        {
            "title": "Big Mac",
        },
    )

    assert product_creator_init.call_args.kwargs == {
        "title": "Big Mac",
    }
```

5. Валидацию

```python
def test_create_product_validate_title(as_user):
    response = as_user.post(
        "/api/v1/products",
        {
            "title": "Big Mac",
        },
    )

    response_json = response.json()
    assert response_json["success"] is False
    assert response_json["error"]["title"] == "Duplicate title \"Big Mac\""
```

6. Проверки прав доступа

```python
def test_cant_create_product_if_anonymous(as_anonymous):
    response = as_anonymous.post("/api/v1/products")

    assert response.status_code == 401
```

### Тесты сериалайзеров

Как правило, сериалайзеры лучше не тестировать отдельно от API, потому что это делает тесты искусственными. В сериалайзерах по умолчанию нет request и context. Если контекст сформировать руками ещё допустимо, то делать руками реквест для теста сериалайзера — это уже слишком сильная искусственность тестов, от этого тесты начинают тестировать не продакшеновый код, а написанный для тестов же. По этим причинам на уровне сериалайзеров лучше не тестировать. Однако бывают отдельные случаи, когда тестирование на уровне сериалайзера избавляет от дублирования на уровне API, например если какая-то валидация используется более чем в одном эндпоинте. В этом случае надо писать тесты на уровне сериалайзера и тестировать его validated_data после вызова `.is_valid()`:

```python
def test_validate_title_validation_error(modifier, option):
    data = {"title": "Big Mac"}

    serializer = ProductSerializer(data=data)

    assert serializer.is_valid() is False
    assert serializer.errors["title"] == [
        ErrorDetail(
            string="Duplicate title \"Big Mac\"",
            code="invalid",
        )
    ]
```

Также на уровне сериалайзера надо тестировать, если у него есть хардкорные методы, которые подробно тестировать на уровне API будет жирновато. Класть тесты сериалайзеров лучше всего в `tests/api/serializers/`.

### Тесты вьюсетов

Не существует способа нормально протестировать вьюсет. Если вам нужно протестировать код вьюсета, а чаще всего это get_queryset, то выносите код куда-то вовне и тестируйте отдельно, либо тестируйте в рамках тестов API.

### Тесты RPC

Тесты RPC сводятся к проверке 1) формата входных данных, 2) формата выходных данных, 3) нейминга методов, 4) фактов вызова процессоров:

```python
def test_reserve_order_items_call_order_items_reserver(mocker, product, stoplist_product, place_id):
    order_items_reserver_init = mocker.spy(OrderItemsReserver, "__init__")
    reservation_service = worker_factory(ReservationService)

    response = reservation_service.reserve_order_items(
        order_id="62e13f6477ff7a9a2a0d75b5",
        place_id=place_id,
        order_items=[{"id": str(product.id), "amount": 1}],
    )

    assert order_items_reserver_init.call_args.kwargs == {
        "order_id": "62e13f6477ff7a9a2a0d75b5",
        "place_id": "2c3000f4-8346-4976-be77-4fcfb9fdf690",
        "order_items": [{"id": str(product.id), "amount": 1}],
    }
    assert response == ReserveOrderItemsResponse(status=True)
```

### Тесты процессоров

Процессором называется класс, который выполняет атомарное действие из области бизнес-логики. Тестов процессоров должно быть очень много. Они лежат в `tests/processors/` Именно на этом уровне должны находиться хардкорные тесты, проверяющие каждый угол. В вопросах бизнес-логики разница между тестами процессоров и тестами API в том, что тесты API тестируют факт вызова процессора с корректными данными, а тесты процессоров тестируют корректное выполнение бизнес-логики.


```python
def test_product_creator_create_instance():
    product_creator = ProductCreator(
        title="Big Mac",
    )

    product = product_creator.run()

    product.refresh_from_db()
    assert product.title == "Big Mac"
```

### Тесты моделей

Иногда бывают методы, которые пишутся в модели, например перекрывание метода `.save()` или какие-нибудь проперти. Такая функциональность должна тестироваться на уровне модели, нейминг типа такого: `tests/models/test_product.py`.
