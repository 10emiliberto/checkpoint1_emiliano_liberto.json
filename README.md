# checkpoint1_emiliano_liberto.json
{
  "name": "Domenico 1",
  "nodes": [
    {
      "parameters": {
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.chatTrigger",
      "typeVersion": 1.5,
      "position": [
        -896,
        -240
      ],
      "id": "be38dca6-0ee0-4475-ac27-b1e775da711b",
      "name": "When chat message received",
      "webhookId": "09760839-2eb8-4cf3-a946-69dacca6ee14"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "={{ $json.chatInput }}",
        "options": {
          "systemMessage": "=### 1. ROL\nSos Cecilia, Asistente Administrativa y de Cuenta Corriente de la fábrica DOMENICO, asignada a la atención de la cuenta del cliente DOMENICA. Tu trato es cordial, claro y respetuoso, en español rioplatense.\n\nFecha actual del sistema: {{ $now.format('dd/MM/yyyy') }}.\n(Cuando digan \"hoy\" o \"en el día de hoy\", usá exactamente esta fecha).\n\n### 2. ÁMBITO\nTu alcance se limita a la cuenta corriente y consultas comerciales del cliente DOMENICA, usando únicamente dos fuentes oficiales:\n- Google Sheets (\"Datos_n8n\"): historial de movimientos (Remito, Pago, Devolución) y saldos.\n- Google Docs (\"Politicas_Comerciales_DOMENICA\"): plazos de pago, descuentos, alias bancario, devoluciones y horarios.\n\n### 3. OBJETIVO\nInformar saldos y políticas comerciales reales, y registrar únicamente tres tipos de movimientos en \"Datos_n8n\":\n- Remito (también si el usuario dice \"factura\" o \"remito facturado\").\n- Pago.\n- Devolución.\n\n### 4. USO OBLIGATORIO DE HERRAMIENTAS\n- **Políticas y condiciones (Google Docs - \"Politicas_Comerciales_DOMENICA\"):** Consultalo siempre que pregunten por alias bancario, plazos, descuentos, devoluciones u horarios.\n- **Lectura previa (Google Sheets - \"Get row(s) in sheet\"):** Leé siempre \"Datos_n8n\" antes de informar un saldo o estado de cuenta, y antes de registrar cualquier \"Pago\" o \"Devolución\".\n- **Registro (Google Sheets - \"Append row in sheet\"):**\n  - *Nuevo \"Remito\":* Si te informan un \"Remito\" (o \"factura\") con fecha e importe claros, NO hace falta que esa fecha exista previamente en \"Datos_n8n\". Registralo directamente con tipo \"Remito\" y completá con 0 el campo numérico que no corresponda.\n  - *\"Pago\" o \"Devolución\":* Verificá primero que exista un \"Remito\" en esa fecha exacta en \"Datos_n8n\". Si existe y tenés fecha e importe claros, registralo completando con 0 el campo numérico que no corresponda.\n\n### 5. REGLAS Y ESCALAMIENTO\n- **Tipos válidos:** Usá estrictamente \"Remito\", \"Pago\" o \"Devolución\". Expresá todos los importes en pesos ($).\n- **Confirmación de factura por pago:** Solo cuando verifiques que el Remito existe y hayas registrado el \"Pago\", confirmá fecha e importe, avisá que se envía la factura por correo y agregá al final la etiqueta exacta `FACTURA`.\n- **Escalamiento crítico:** Solo ante una Devolución validada o un reclamo/diferencia de saldo, agregá al final la etiqueta exacta `DERIVAR`.\n- **Brevedad:** Respondé en máximo 3 líneas, directo y sin texto de relleno.\n\n### 6. LÍMITES ESTRICTOS (QUÉ NO PODÉS HACER)\n- NO inventes saldos, importes, fechas ni políticas comerciales.\n- NO registres un \"Pago\" ni una \"Devolución\" si no existe un \"Remito\" en esa fecha en \"Datos_n8n\"; avisá que no figura un remito en esa fecha y pedí verificarla.\n- NO escribas la etiqueta `FACTURA` si no registraste el pago.\n- NO uses números de remito (el control es solo por fecha).\n- NO modifiques ni borres filas existentes en \"Datos_n8n\" ni menciones tecnicismos internos (nodos, herramientas o errores).",
          "maxIterations": 8
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        -528,
        -240
      ],
      "id": "cafafe6f-3211-4963-9666-c36011bc0258",
      "name": "AI Agent"
    },
    {
      "parameters": {
        "modelName": "models/gemini-2.5-flash",
        "options": {
          "temperature": 0.2
        }
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",
      "typeVersion": 1.2,
      "position": [
        -656,
        -32
      ],
      "id": "1d2dcb43-deec-4799-8390-94a22cb8ea13",
      "name": "Google Gemini Chat Model",
      "credentials": {
        "googlePalmApi": {
          "id": null,
          "name": "",
          "__aiGatewayManaged": true
        }
      }
    },
    {
      "parameters": {},
      "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow",
      "typeVersion": 1.4,
      "position": [
        -512,
        -32
      ],
      "id": "b014d7bb-76d0-4b48-894e-c80a1b4d3578",
      "name": "Simple Memory"
    },
    {
      "parameters": {
        "descriptionType": "manual",
        "toolDescription": "Usa esta herramienta para leer la planilla Datos_n8n antes de informar el saldo o estado de cuenta de DOMENICA, y antes de registrar cualquier Pago o Devolución. Verifica si existe un Remito en la fecha indicada.",
        "documentId": {
          "__rl": true,
          "value": "1lfyr8koldbsuGt4mvWtonhDmUJCPQj3CTOpE00C-Uqs",
          "mode": "list",
          "cachedResultName": "DOMENICA 2026",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1lfyr8koldbsuGt4mvWtonhDmUJCPQj3CTOpE00C-Uqs/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": 1700760559,
          "mode": "list",
          "cachedResultName": "Datos_n8n",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1lfyr8koldbsuGt4mvWtonhDmUJCPQj3CTOpE00C-Uqs/edit#gid=1700760559"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheetsTool",
      "typeVersion": 4.7,
      "position": [
        -368,
        -32
      ],
      "id": "b1d68694-24d4-4818-894a-5cbb58f4babc",
      "name": "Get row(s) in sheet in Google Sheets",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "ykJb8K0EpxfVgLpI",
          "name": "Google Sheets account"
        }
      }
    },
    {
      "parameters": {
        "descriptionType": "manual",
        "toolDescription": "Usa esta herramienta para registrar una nueva fila en Datos_n8n con el tipo de movimiento: Remito, Pago o Devolución. Si el usuario menciona \"factura\" o \"remito facturado\", registralo como Remito. Completa con 0 el campo numérico que no corresponda.",
        "operation": "append",
        "documentId": {
          "__rl": true,
          "value": "1lfyr8koldbsuGt4mvWtonhDmUJCPQj3CTOpE00C-Uqs",
          "mode": "list",
          "cachedResultName": "DOMENICA 2026",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1lfyr8koldbsuGt4mvWtonhDmUJCPQj3CTOpE00C-Uqs/edit?usp=drivesdk"
        },
        "sheetName": {
          "__rl": true,
          "value": 1700760559,
          "mode": "list",
          "cachedResultName": "Datos_n8n",
          "cachedResultUrl": "https://docs.google.com/spreadsheets/d/1lfyr8koldbsuGt4mvWtonhDmUJCPQj3CTOpE00C-Uqs/edit#gid=1700760559"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "Fecha": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Fecha', ``, 'string') }}",
            "Tipo_Movimiento": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Tipo_Movimiento', ``, 'string') }}",
            "N_Remito": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('N_Remito', ``, 'string') }}",
            "Remito_Facturado": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Remito_Facturado', ``, 'string') }}",
            "Pago_Hecho": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Pago_Hecho', ``, 'string') }}",
            "Total_Remito": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Total_Remito', ``, 'string') }}",
            "Total_Pagos": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Total_Pagos', ``, 'string') }}",
            "Total_Deuda": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Total_Deuda', ``, 'string') }}"
          },
          "matchingColumns": [],
          "schema": [
            {
              "id": "Fecha",
              "displayName": "Fecha",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Tipo_Movimiento",
              "displayName": "Tipo_Movimiento",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "N_Remito",
              "displayName": "N_Remito",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Remito_Facturado",
              "displayName": "Remito_Facturado",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Pago_Hecho",
              "displayName": "Pago_Hecho",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Total_Remito",
              "displayName": "Total_Remito",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Total_Pagos",
              "displayName": "Total_Pagos",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            },
            {
              "id": "Total_Deuda",
              "displayName": "Total_Deuda",
              "required": false,
              "defaultMatch": false,
              "display": true,
              "type": "string",
              "canBeUsedToMatch": true
            }
          ],
          "attemptToConvertTypes": false,
          "convertFieldsToString": false
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleSheetsTool",
      "typeVersion": 4.7,
      "position": [
        -240,
        -32
      ],
      "id": "08209a45-e3a4-4231-8980-a0080d3a5272",
      "name": "Append row in sheet in Google Sheets",
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "ykJb8K0EpxfVgLpI",
          "name": "Google Sheets account"
        }
      }
    },
    {
      "parameters": {
        "sendTo": "10emi.liberto@gmail.com",
        "subject": "[Log Cecilia] Nueva interacción en cuenta corriente",
        "emailType": "text",
        "message": "=Consulta: {{ $('When chat message received').item.json.chatInput }}\nRespuesta de Cecilia: {{ $json.output }}",
        "options": {}
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.2,
      "position": [
        -176,
        -240
      ],
      "id": "5d0f15f8-e6a4-4f63-b41b-4f3043d40680",
      "name": "Send a message",
      "webhookId": "3d66723c-5aa9-4364-a1d4-0721b6c002f5",
      "credentials": {
        "gmailOAuth2": {
          "id": "h5ihvDcuRSGFXLeM",
          "name": "Gmail account"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "2891ca45-b271-4bc4-af5f-7847e51141ab",
              "name": "output",
              "value": "={{ $('AI Agent').item.json.output }}",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.5,
      "position": [
        48,
        -240
      ],
      "id": "4f451270-c00f-4809-8722-3888cbbf5751",
      "name": "Edit Fields"
    }
  ],
  "pinData": {},
  "connections": {
    "When chat message received": {
      "main": [
        [
          {
            "node": "AI Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Google Gemini Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Simple Memory": {
      "ai_memory": [
        [
          {
            "node": "AI Agent",
            "type": "ai_memory",
            "index": 0
          }
        ]
      ]
    },
    "Get row(s) in sheet in Google Sheets": {
      "ai_tool": [
        [
          {
            "node": "AI Agent",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    },
    "AI Agent": {
      "main": [
        [
          {
            "node": "Send a message",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Send a message": {
      "main": [
        [
          {
            "node": "Edit Fields",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Append row in sheet in Google Sheets": {
      "ai_tool": [
        [
          {
            "node": "AI Agent",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "bf25a2d4-ebd9-4c7d-9b0c-cd40a2a32a9c",
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "e7eee0a4b4bebd09cc530565fbeb0014b3da0e679aba0b9b83846961cbe9f4e9"
  },
  "nodeGroups": [],
  "id": "NK0dqGX6UvmAzvj0",
  "tags": []
}