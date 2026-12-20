# Отчет по ДЗ 5

Я нарешал на 10

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ
команда
```bash
curl "$url" -i \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -d '{
        "jsonrpc": "2.0",
        "method": "initialize",
        "id": 1,
        "params": {
            "clientInfo": {
                "name": "alexander_po",
                "version": "0.1"
            },
            "protocolVersion": "2025-11-25",
            "capabilities": {}
        }
    }' 
```

ответ 
```bash
HTTP/1.1 200 OK
Content-Length: 275
Connection: keep-alive
Content-Type: application/json
Date: Sun, 20 Dec 2026 18:39:19 GMT
Keep-Alive: timeout=4
Proxy-Connection: keep-alive
Server: uvicorn

{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "capabilities": {
            "prompts": {
                "listChanged": false
            },
            "resources": {
                "listChanged": false,
                "subscribe": false
            },
            "tools": {
                "listChanged": false
            }
        },
        "protocolVersion": "2025-11-25",
        "serverInfo": {
            "name": "\u041a\u043b\u0443\u0431\u043d\u043e\u0435 \u0440\u0430\u0441\u043f\u0438\u0441\u0430\u043d\u0438\u0435",
            "version": "0.1.0"
        }
    }
}
```

- `notifications/initialized`: моя команда и HTTP-статус
```bash
curl "$url" -i \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{
        "jsonrpc": "2.0",
        "method": "notifications/initialized"
    }'
```

ответ
```bash
HTTP/1.1 202 Accepted
Content-Length: 0
Connection: keep-alive
Content-Type: application/json
Date: Sun, 20 Dec 2026 18:41:07 GMT
Keep-Alive: timeout=4
Proxy-Connection: keep-alive
Server: uvicorn
```


- `tools/list`: моя команда и ответ
моя команда
```bash
curl "$url" -i \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{
        "jsonrpc": "2.0",
        "method": "tools/list",
        "id": 2
    }'
```

ответ

```bash
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "tools": [
            {
                "description": "Проверить связь с сервером",
                "inputSchema": {
                    "properties": {},
                    "type": "object",
                    "title": "pingArguments"
                },
                "name": "ping",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": ["result"],
                    "type": "object"
                }
            }
        ]
    }
}
```

- `tools/call`: моя команда и ответ
моя команда
```bash
curl "$url" -i \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{
        "jsonrpc": "2.0",
        "method": "tools/call",
        "id": 3,
        "params": {
            "name": "ping",
            "arguments": {}
        }
    }'
```

ответ
```bash
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "content": [
            {
                "text": "pong",
                "type": "text"
            }
        ],
        "isError": false,
        "structuredContent": {
            "result": "pong"
        }
    }
}
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

после вызова tool list там в ответе явно указано
```bash
"inputSchema": {
    "properties": {},
    "type": "object",
    "title": "pingArguments"
},
```

мораль: аргументы никакие передавать не надо, на вход json-объект (поэтому в моем tools/call в параметрах указано `"arguments": {}`)


## 6. Поиск аудитории на localhost

- Вывод тестов:
```bash
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска:
снова выполнил команды 1-3, после tools/list получил
```bash
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "tools": [
            {
                "description": "Проверить связь с сервером",
                "inputSchema": {
                    "properties": {},
                    "type": "object",
                    "title": "pingArguments"
                },
                "name": "ping",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": ["result"],
                    "type": "object",
                    "title": "pingOutput"
                }
            },
            {
                "description": "Найти аудиторию клуба по точному идентификатору",
                "inputSchema": {
                    "properties": {
                        "club_id": {
                            "title": "Club Id",
                            "type": "string"
                        }
                    },
                    "required": ["club_id"],
                    "type": "object",
                    "title": "lookup_club_roomArguments"
                },
                "name": "lookup_club_room",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": ["result"],
                    "type": "object",
                    "title": "lookup_club_roomOutput"
                }
            }
        ]
    }
}
```

видно, что появилась вторая функция, на вход ожидает `string`

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

если передать `orbit`:

```bash
curl "$url" -i \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{
        "jsonrpc": "2.0",
        "method": "tools/call",
        "id": 3,
        "params": {
            "name": "lookup_club_room",
            "arguments": {"club_id": "orbit"}
        }
    }'
```
ответ:
```bash
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "content": [
            {
                "text": "Б-204",
                "type": "text"
            }
        ],
        "isError": false,
        "structuredContent": {
            "result": "Б-204"
        }
    }
}
```

все нашлось, как и ожидалось.

если передать `ORBIT`:

```bash
curl "$url" -i \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    -d '{
        "jsonrpc": "2.0",
        "method": "tools/call",
        "id": 3,
        "params": {
            "name": "lookup_club_room",
            "arguments": {"club_id": "ORBIT"}
        }
    }'
```
ответ:
```bash
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "content": [
            {
                "text": "Клуб не найден",
                "type": "text"
            }
        ],
        "isError": false,
        "structuredContent": {
            "result": "Клуб не найден"
        }
    }
}
```

тоже ожидаемо, тк проверку делали чувствительной к регистру.

\* -- здесь и выше иногда писал команды вида
```bash
curl "$url" -s \
    ' ... \
    } ' | python3 -m json.tool --no-ensure-ascii
```
чтобы получать форматирование как надо

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
`Dockerfile` и так приложен, на него можно посмотреть. потом

```bash
docker build -t club-server .
docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-server
```

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
`docker ps` возвращает
```bash
CONTAINER ID   IMAGE         COMMAND                  CREATED          STATUS          PORTS                      NAMES
3790b82906e9   club-server   "python server.py --…"   19 seconds ago   Up 18 seconds   127.0.0.1:8000->8000/tcp   club-mcp
```
при этом на `curl http://127.0.0.1:8000/healthz` получает `{"status":"ok"}`.

выполним аналогичные команды (порт внешне будто бы не поменялся, поэтому команды идентичны)

после такой же команды на `tool/list` получилили

```bash
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "tools": [
            {
                "description": "\u041f\u0440\u043e\u0432\u0435\u0440\u0438\u0442\u044c \u0441\u0432\u044f\u0437\u044c \u0441 \u0441\u0435\u0440\u0432\u0435\u0440\u043e\u043c",
                "inputSchema": {
                    "properties": {},
                    "type": "object",
                    "title": "pingArguments"
                },
                "name": "ping",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": [
                        "result"
                    ],
                    "type": "object",
                    "title": "pingOutput"
                }
            },
            {
                "description": "\u041d\u0430\u0439\u0442\u0438 \u0430\u0443\u0434\u0438\u0442\u043e\u0440\u0438\u044e \u043a\u043b\u0443\u0431\u0430 \u043f\u043e \u0442\u043e\u0447\u043d\u043e\u043c\u0443 \u0438\u0434\u0435\u043d\u0442\u0438\u0444\u0438\u043a\u0430\u0442\u043e\u0440\u0443",
                "inputSchema": {
                    "properties": {
                        "club_id": {
                            "title": "Club Id",
                            "type": "string"
                        }
                    },
                    "required": [
                        "club_id"
                    ],
                    "type": "object",
                    "title": "lookup_club_roomArguments"
                },
                "name": "lookup_club_room",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": [
                        "result"
                    ],
                    "type": "object",
                    "title": "lookup_club_roomOutput"
                }
            }
        ]
    }
}
```

аналогичну постучимся в lookup_club и получим:

```bash
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "content": [
            {
                "text": "\u0411-204",
                "type": "text"
            }
        ],
        "isError": false,
        "structuredContent": {
            "result": "\u0411-204"
        }
    }
}
```

(`\u0411` это действительно кириллическая Б, так что все верно).


## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):

настроил через `codex`, в настройках

добавить mcp > в качестве url `http://127.0.0.1:8000/mcp`, остальное оставил пустым.

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
https://chatgpt.com/s/cx_6b282b57ca9081918ddc6717128574fc

![демонстрация использования mcp через codex](./proof_codex.png)