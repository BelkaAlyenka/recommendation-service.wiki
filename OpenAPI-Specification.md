# Спецификация REST API (OpenAPI / Swagger)

Настоящий документ содержит спецификацию всех публичных эндпоинтов микросервиса в формате **OpenAPI 3.0**. Документация описывает структуру запросов, ответов, поддерживаемые методы и коды состояний HTTP.

```yaml
openapi: 3.0.3
info:
  title: StarBank Recommendation Service API
  description: API сервиса персональных банковских рекомендаций и управления бизнес-правилами
  version: 1.0.0
paths:
  /recommendation/{user_id}:
    get:
      summary: Получить персональные рекомендации для пользователя
      operationId: getRecommendation
      parameters:
        - name: user_id
          in: path
          required: true
          description: Уникальный идентификатор пользователя (UUID)
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Успешное формирование списка рекомендаций
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/RecommendationResponseDto'
        '400':
          description: Некорректный формат UUID пользователя

  /rule:
    get:
      summary: Получить список всех динамических правил
      operationId: getAllRules
      responses:
        '200':
          description: Успешный возврат списка правил
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/RuleListContainerDto'
    post:
      summary: Создать новое динамическое правило
      operationId: createRule
      requestBody:
        required: true
        content:
          application/json:
            schema:
              \$ref: '#/components/schemas/RuleDto'
      responses:
        '200':
          description: Правило успешно создано
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/RuleDto'

  /rule/stats:
    get:
      summary: Получить статистику срабатывания правил
      operationId: getRuleStats
      responses:
        '200':
          description: Успешный возврат агрегированной статистики
          content:
            application/json:
              schema:
                \$ref: '#/components/schemas/RuleStatsResponseDto'

  /rule/{product_id}:
    delete:
      summary: Удалить динамическое правило по идентификатору продукта
      operationId: deleteRule
      parameters:
        - name: product_id
          in: path
          required: true
          description: UUID продукта, ассоциированного с правилом
          schema:
            type: string
            format: uuid
      responses:
        '204':
          description: Правило успешно удалено (No Content)

  /management/clear-caches:
    post:
      summary: Полная очистка локального кэша приложения
      operationId: clearCaches
      responses:
        '200':
          description: Кэш успешно очищен

  /management/info:
    get:
      summary: Получить информацию о наименовании и версии сборки
      operationId: getInfo
      responses:
        '200':
          description: Успешный возврат метаданных приложения
          content:
            application/json:
              schema:
                type: object
                additionalProperties:
                  type: string

components:
  schemas:
    RecommendationResponseDto:
      type: object
      properties:
        user_id:
          type: string
          format: uuid
        recommendations:
          type: array
          items:
            \$ref: '#/components/schemas/RecommendationDto'
    RecommendationDto:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
          example: "Top Saving"
        text:
          type: string
          example: "Откройте свою собственную «Копилку»..."
    RuleListContainerDto:
      type: object
      properties:
        rules:
          type: array
          items:
            \$ref: '#/components/schemas/RuleDto'
    RuleDto:
      type: object
      properties:
        id:
          type: string
          format: uuid
        product_name:
          type: string
        product_id:
          type: string
          format: uuid
        product_text:
          type: string
    RuleStatsResponseDto:
      type: object
      properties:
        stats:
          type: array
          items:
            \$ref: '#/components/schemas/RuleStatDto'
    RuleStatDto:
      type: object
      properties:
        rule_id:
          type: string
          format: uuid
        count:
          type: integer
          example: 42
```
