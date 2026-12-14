__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "parse",
        "optional": false,
        "typeAnnotation": null,
        "start": 17,
        "end": 22
      },
      "generator": false,
      "async": false,
      "declare": true,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "chunks",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSArrayType",
              "elementType": {
                "type": "TSStringKeyword",
                "start": 31,
                "end": 37
              },
              "start": 31,
              "end": 39
            },
            "start": 29,
            "end": 39
          },
          "start": 23,
          "end": 39
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSArrayType",
          "elementType": {
            "type": "TSStringKeyword",
            "start": 42,
            "end": 48
          },
          "start": 42,
          "end": 50
        },
        "start": 40,
        "end": 50
      },
      "body": null,
      "expression": false,
      "start": 0,
      "end": 51
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "cases",
            "optional": false,
            "typeAnnotation": null,
            "start": 59,
            "end": 64
          },
          "init": {
            "type": "TSAsExpression",
            "expression": {
              "type": "ArrayExpression",
              "elements": [
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 71,
                        "end": 77
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\b",
                            "raw": "'\\u{8}'",
                            "start": 80,
                            "end": 87
                          }
                        ],
                        "start": 79,
                        "end": 88
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 71,
                      "end": 88
                    }
                  ],
                  "start": 70,
                  "end": 89
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 93,
                        "end": 99
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\b\b\b",
                            "raw": "'\\u{8}\\u{8}\\u{8}'",
                            "start": 102,
                            "end": 119
                          }
                        ],
                        "start": 101,
                        "end": 120
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 93,
                      "end": 120
                    }
                  ],
                  "start": 92,
                  "end": 121
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 125,
                        "end": 131
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\b\u001b[A\b",
                            "raw": "'\\u{8}\\u{1B}[A\\u{8}'",
                            "start": 134,
                            "end": 154
                          }
                        ],
                        "start": 133,
                        "end": 155
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 125,
                      "end": 155
                    }
                  ],
                  "start": 124,
                  "end": 156
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 160,
                        "end": 166
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\ttest",
                            "raw": "'\\ttest'",
                            "start": 169,
                            "end": 177
                          }
                        ],
                        "start": 168,
                        "end": 178
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 160,
                      "end": 178
                    }
                  ],
                  "start": 159,
                  "end": 179
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 183,
                        "end": 189
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\rtest",
                            "raw": "'\\rtest'",
                            "start": 192,
                            "end": 200
                          }
                        ],
                        "start": 191,
                        "end": 201
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 183,
                      "end": 201
                    }
                  ],
                  "start": 182,
                  "end": 202
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 206,
                        "end": 212
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\u001b[A\u001b[B",
                            "raw": "'\\u{1B}[A\\u{7F}\\u{1B}[B'",
                            "start": 215,
                            "end": 239
                          }
                        ],
                        "start": 214,
                        "end": 240
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 206,
                      "end": 240
                    }
                  ],
                  "start": 205,
                  "end": 241
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 245,
                        "end": 251
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\u001b[A",
                            "raw": "'\\u{1B}[A\\u{7F}\\u{7F}'",
                            "start": 254,
                            "end": 276
                          }
                        ],
                        "start": 253,
                        "end": 277
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 245,
                      "end": 277
                    }
                  ],
                  "start": 244,
                  "end": 278
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 282,
                        "end": 288
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "abc",
                            "raw": "'abc\\u{7F}'",
                            "start": 291,
                            "end": 302
                          }
                        ],
                        "start": 290,
                        "end": 303
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 282,
                      "end": 303
                    }
                  ],
                  "start": 281,
                  "end": 304
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 308,
                        "end": 314
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "abc",
                            "raw": "'abc\\u{7F}\\u{7F}\\u{7F}'",
                            "start": 317,
                            "end": 340
                          }
                        ],
                        "start": 316,
                        "end": 341
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 308,
                      "end": 341
                    }
                  ],
                  "start": 307,
                  "end": 342
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 346,
                        "end": 352
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "abcd",
                            "raw": "'ab\\u{7F}cd'",
                            "start": 355,
                            "end": 367
                          }
                        ],
                        "start": 354,
                        "end": 368
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 346,
                      "end": 368
                    }
                  ],
                  "start": 345,
                  "end": 369
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 373,
                        "end": 379
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "",
                            "raw": "'\\u{7F}'",
                            "start": 382,
                            "end": 390
                          }
                        ],
                        "start": 381,
                        "end": 391
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 373,
                      "end": 391
                    }
                  ],
                  "start": 372,
                  "end": 392
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 396,
                        "end": 402
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\b",
                            "raw": "'\\u{7F}\\u{8}\\u{7F}'",
                            "start": 405,
                            "end": 424
                          }
                        ],
                        "start": 404,
                        "end": 425
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 396,
                      "end": 425
                    }
                  ],
                  "start": 395,
                  "end": 426
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 430,
                        "end": 436
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "\u001b[A",
                            "raw": "'\\u{7F}\\u{7F}\\u{1B}[A'",
                            "start": 439,
                            "end": 461
                          }
                        ],
                        "start": 438,
                        "end": 462
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 430,
                      "end": 462
                    }
                  ],
                  "start": 429,
                  "end": 463
                },
                {
                  "type": "ObjectExpression",
                  "properties": [
                    {
                      "type": "Property",
                      "kind": "init",
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "chunks",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 467,
                        "end": 473
                      },
                      "value": {
                        "type": "ArrayExpression",
                        "elements": [
                          {
                            "type": "Literal",
                            "value": "",
                            "raw": "'\\u{7F}\\u{7F}\\u{7F}'",
                            "start": 476,
                            "end": 496
                          }
                        ],
                        "start": 475,
                        "end": 497
                      },
                      "method": false,
                      "shorthand": false,
                      "computed": false,
                      "optional": false,
                      "start": 467,
                      "end": 497
                    }
                  ],
                  "start": 466,
                  "end": 498
                }
              ],
              "start": 67,
              "end": 501
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "const",
                "optional": false,
                "typeAnnotation": null,
                "start": 505,
                "end": 510
              },
              "typeArguments": null,
              "start": 505,
              "end": 510
            },
            "start": 67,
            "end": 510
          },
          "definite": false,
          "start": 59,
          "end": 510
        }
      ],
      "declare": false,
      "start": 53,
      "end": 511
    },
    {
      "type": "ForOfStatement",
      "await": false,
      "left": {
        "type": "VariableDeclaration",
        "kind": "const",
        "declarations": [
          {
            "type": "VariableDeclarator",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "testCase",
              "optional": false,
              "typeAnnotation": null,
              "start": 524,
              "end": 532
            },
            "init": null,
            "definite": false,
            "start": 524,
            "end": 532
          }
        ],
        "declare": false,
        "start": 518,
        "end": 532
      },
      "right": {
        "type": "Identifier",
        "decorators": [],
        "name": "cases",
        "optional": false,
        "typeAnnotation": null,
        "start": 536,
        "end": 541
      },
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "parse",
                "optional": false,
                "typeAnnotation": null,
                "start": 546,
                "end": 551
              },
              "typeArguments": null,
              "arguments": [
                {
                  "type": "MemberExpression",
                  "object": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "testCase",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 552,
                    "end": 560
                  },
                  "property": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "chunks",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 561,
                    "end": 567
                  },
                  "optional": false,
                  "computed": false,
                  "start": 552,
                  "end": 567
                }
              ],
              "optional": false,
              "start": 546,
              "end": 568
            },
            "directive": null,
            "start": 546,
            "end": 569
          }
        ],
        "start": 543,
        "end": 571
      },
      "start": 513,
      "end": 571
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 572
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "declare",
    "start": 0,
    "end": 7
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 8,
    "end": 16
  },
  {
    "type": "Identifier",
    "value": "parse",
    "start": 17,
    "end": 22
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 22,
    "end": 23
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 23,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 29,
    "end": 30
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 31,
    "end": 37
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 37,
    "end": 38
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 38,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 39,
    "end": 40
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 40,
    "end": 41
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 42,
    "end": 48
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 48,
    "end": 49
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 49,
    "end": 50
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 50,
    "end": 51
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 53,
    "end": 58
  },
  {
    "type": "Identifier",
    "value": "cases",
    "start": 59,
    "end": 64
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 65,
    "end": 66
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 67,
    "end": 68
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 70,
    "end": 71
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 71,
    "end": 77
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 77,
    "end": 78
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 79,
    "end": 80
  },
  {
    "type": "String",
    "value": "'\\u{8}'",
    "start": 80,
    "end": 87
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 87,
    "end": 88
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 88,
    "end": 89
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 89,
    "end": 90
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 92,
    "end": 93
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 93,
    "end": 99
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 99,
    "end": 100
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 101,
    "end": 102
  },
  {
    "type": "String",
    "value": "'\\u{8}\\u{8}\\u{8}'",
    "start": 102,
    "end": 119
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 119,
    "end": 120
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 120,
    "end": 121
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 121,
    "end": 122
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 124,
    "end": 125
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 125,
    "end": 131
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 131,
    "end": 132
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 133,
    "end": 134
  },
  {
    "type": "String",
    "value": "'\\u{8}\\u{1B}[A\\u{8}'",
    "start": 134,
    "end": 154
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 154,
    "end": 155
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 155,
    "end": 156
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 156,
    "end": 157
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 159,
    "end": 160
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 160,
    "end": 166
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 166,
    "end": 167
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 168,
    "end": 169
  },
  {
    "type": "String",
    "value": "'\\ttest'",
    "start": 169,
    "end": 177
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 177,
    "end": 178
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 178,
    "end": 179
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 179,
    "end": 180
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 182,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 183,
    "end": 189
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 189,
    "end": 190
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 191,
    "end": 192
  },
  {
    "type": "String",
    "value": "'\\rtest'",
    "start": 192,
    "end": 200
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 200,
    "end": 201
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 201,
    "end": 202
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 202,
    "end": 203
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 205,
    "end": 206
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 206,
    "end": 212
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 212,
    "end": 213
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 214,
    "end": 215
  },
  {
    "type": "String",
    "value": "'\\u{1B}[A\\u{7F}\\u{1B}[B'",
    "start": 215,
    "end": 239
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 239,
    "end": 240
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 240,
    "end": 241
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 241,
    "end": 242
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 244,
    "end": 245
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 245,
    "end": 251
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 251,
    "end": 252
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 253,
    "end": 254
  },
  {
    "type": "String",
    "value": "'\\u{1B}[A\\u{7F}\\u{7F}'",
    "start": 254,
    "end": 276
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 276,
    "end": 277
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 277,
    "end": 278
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 278,
    "end": 279
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 281,
    "end": 282
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 282,
    "end": 288
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 288,
    "end": 289
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 290,
    "end": 291
  },
  {
    "type": "String",
    "value": "'abc\\u{7F}'",
    "start": 291,
    "end": 302
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 302,
    "end": 303
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 303,
    "end": 304
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 304,
    "end": 305
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 307,
    "end": 308
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 308,
    "end": 314
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 314,
    "end": 315
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 316,
    "end": 317
  },
  {
    "type": "String",
    "value": "'abc\\u{7F}\\u{7F}\\u{7F}'",
    "start": 317,
    "end": 340
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 340,
    "end": 341
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 341,
    "end": 342
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 342,
    "end": 343
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 345,
    "end": 346
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 346,
    "end": 352
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 352,
    "end": 353
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 354,
    "end": 355
  },
  {
    "type": "String",
    "value": "'ab\\u{7F}cd'",
    "start": 355,
    "end": 367
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 367,
    "end": 368
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 368,
    "end": 369
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 369,
    "end": 370
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 372,
    "end": 373
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 373,
    "end": 379
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 379,
    "end": 380
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 381,
    "end": 382
  },
  {
    "type": "String",
    "value": "'\\u{7F}'",
    "start": 382,
    "end": 390
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 390,
    "end": 391
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 391,
    "end": 392
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 392,
    "end": 393
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 395,
    "end": 396
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 396,
    "end": 402
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 402,
    "end": 403
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 404,
    "end": 405
  },
  {
    "type": "String",
    "value": "'\\u{7F}\\u{8}\\u{7F}'",
    "start": 405,
    "end": 424
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 424,
    "end": 425
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 425,
    "end": 426
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 426,
    "end": 427
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 429,
    "end": 430
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 430,
    "end": 436
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 436,
    "end": 437
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 438,
    "end": 439
  },
  {
    "type": "String",
    "value": "'\\u{7F}\\u{7F}\\u{1B}[A'",
    "start": 439,
    "end": 461
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 461,
    "end": 462
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 462,
    "end": 463
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 463,
    "end": 464
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 466,
    "end": 467
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 467,
    "end": 473
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 473,
    "end": 474
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 475,
    "end": 476
  },
  {
    "type": "String",
    "value": "'\\u{7F}\\u{7F}\\u{7F}'",
    "start": 476,
    "end": 496
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 496,
    "end": 497
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 497,
    "end": 498
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 498,
    "end": 499
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 500,
    "end": 501
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 502,
    "end": 504
  },
  {
    "type": "Identifier",
    "value": "const",
    "start": 505,
    "end": 510
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 510,
    "end": 511
  },
  {
    "type": "Keyword",
    "value": "for",
    "start": 513,
    "end": 516
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 517,
    "end": 518
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 518,
    "end": 523
  },
  {
    "type": "Identifier",
    "value": "testCase",
    "start": 524,
    "end": 532
  },
  {
    "type": "Identifier",
    "value": "of",
    "start": 533,
    "end": 535
  },
  {
    "type": "Identifier",
    "value": "cases",
    "start": 536,
    "end": 541
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 541,
    "end": 542
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 543,
    "end": 544
  },
  {
    "type": "Identifier",
    "value": "parse",
    "start": 546,
    "end": 551
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 551,
    "end": 552
  },
  {
    "type": "Identifier",
    "value": "testCase",
    "start": 552,
    "end": 560
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 560,
    "end": 561
  },
  {
    "type": "Identifier",
    "value": "chunks",
    "start": 561,
    "end": 567
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 567,
    "end": 568
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 568,
    "end": 569
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 570,
    "end": 571
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "leading",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSUnionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "x",
                      "raw": "\"\\u{7F}x\"",
                      "start": 23,
                      "end": 32
                    },
                    "start": 23,
                    "end": 32
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "\u00001",
                      "raw": "\"\\u{7F}\\u{0}1\"",
                      "start": 35,
                      "end": 49
                    },
                    "start": 35,
                    "end": 49
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": " ",
                      "raw": "\"\\u{7F}\\u{85}\\u{2028}\"",
                      "start": 52,
                      "end": 74
                    },
                    "start": 52,
                    "end": 74
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "é",
                      "raw": "\"\\u{7F}é\"",
                      "start": 77,
                      "end": 86
                    },
                    "start": 77,
                    "end": 86
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "😀",
                      "raw": "\"\\u{7F}😀\"",
                      "start": 89,
                      "end": 99
                    },
                    "start": 89,
                    "end": 99
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "😀",
                      "raw": "\"😀\\u{7F}\"",
                      "start": 102,
                      "end": 112
                    },
                    "start": 102,
                    "end": 112
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "�",
                      "raw": "\"\\u{7F}\\u{FFFD}\"",
                      "start": 115,
                      "end": 131
                    },
                    "start": 115,
                    "end": 131
                  }
                ],
                "start": 23,
                "end": 131
              },
              "start": 21,
              "end": 131
            },
            "start": 14,
            "end": 131
          },
          "init": null,
          "definite": false,
          "start": 14,
          "end": 131
        }
      ],
      "declare": true,
      "start": 0,
      "end": 132
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "one",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "z",
                  "raw": "\"z\"",
                  "start": 144,
                  "end": 147
                },
                "start": 144,
                "end": 147
              },
              "start": 142,
              "end": 147
            },
            "start": 139,
            "end": 147
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "leading",
            "optional": false,
            "typeAnnotation": null,
            "start": 150,
            "end": 157
          },
          "definite": false,
          "start": 139,
          "end": 157
        }
      ],
      "declare": false,
      "start": 133,
      "end": 158
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "keys",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Literal",
                      "value": "b",
                      "raw": "\"b\\u{7F}\"",
                      "start": 181,
                      "end": 190
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 2,
                          "raw": "2",
                          "start": 192,
                          "end": 193
                        },
                        "start": 192,
                        "end": 193
                      },
                      "start": 190,
                      "end": 193
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 181,
                    "end": 194
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Literal",
                      "value": "😀",
                      "raw": "\"😀\"",
                      "start": 195,
                      "end": 199
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 3,
                          "raw": "3",
                          "start": 201,
                          "end": 202
                        },
                        "start": 201,
                        "end": 202
                      },
                      "start": 199,
                      "end": 202
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 195,
                    "end": 202
                  }
                ],
                "start": 180,
                "end": 203
              },
              "start": 178,
              "end": 203
            },
            "start": 174,
            "end": 203
          },
          "init": null,
          "definite": false,
          "start": 174,
          "end": 203
        }
      ],
      "declare": true,
      "start": 160,
      "end": 204
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "two",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "z",
                  "raw": "\"z\"",
                  "start": 216,
                  "end": 219
                },
                "start": 216,
                "end": 219
              },
              "start": 214,
              "end": 219
            },
            "start": 211,
            "end": 219
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "keys",
            "optional": false,
            "typeAnnotation": null,
            "start": 222,
            "end": 226
          },
          "definite": false,
          "start": 211,
          "end": 226
        }
      ],
      "declare": false,
      "start": 205,
      "end": 227
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 228
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "declare",
    "start": 0,
    "end": 7
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 8,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "leading",
    "start": 14,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 21,
    "end": 22
  },
  {
    "type": "String",
    "value": "\"\\u{7F}x\"",
    "start": 23,
    "end": 32
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 33,
    "end": 34
  },
  {
    "type": "String",
    "value": "\"\\u{7F}\\u{0}1\"",
    "start": 35,
    "end": 49
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 50,
    "end": 51
  },
  {
    "type": "String",
    "value": "\"\\u{7F}\\u{85}\\u{2028}\"",
    "start": 52,
    "end": 74
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 75,
    "end": 76
  },
  {
    "type": "String",
    "value": "\"\\u{7F}é\"",
    "start": 77,
    "end": 86
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 87,
    "end": 88
  },
  {
    "type": "String",
    "value": "\"\\u{7F}😀\"",
    "start": 89,
    "end": 99
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 100,
    "end": 101
  },
  {
    "type": "String",
    "value": "\"😀\\u{7F}\"",
    "start": 102,
    "end": 112
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 113,
    "end": 114
  },
  {
    "type": "String",
    "value": "\"\\u{7F}\\u{FFFD}\"",
    "start": 115,
    "end": 131
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 131,
    "end": 132
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 133,
    "end": 138
  },
  {
    "type": "Identifier",
    "value": "one",
    "start": 139,
    "end": 142
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 142,
    "end": 143
  },
  {
    "type": "String",
    "value": "\"z\"",
    "start": 144,
    "end": 147
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 148,
    "end": 149
  },
  {
    "type": "Identifier",
    "value": "leading",
    "start": 150,
    "end": 157
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 157,
    "end": 158
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 160,
    "end": 167
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 168,
    "end": 173
  },
  {
    "type": "Identifier",
    "value": "keys",
    "start": 174,
    "end": 178
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 178,
    "end": 179
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 180,
    "end": 181
  },
  {
    "type": "String",
    "value": "\"b\\u{7F}\"",
    "start": 181,
    "end": 190
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 190,
    "end": 191
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 192,
    "end": 193
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 193,
    "end": 194
  },
  {
    "type": "String",
    "value": "\"😀\"",
    "start": 195,
    "end": 199
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 199,
    "end": 200
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 201,
    "end": 202
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 202,
    "end": 203
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 203,
    "end": 204
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 205,
    "end": 210
  },
  {
    "type": "Identifier",
    "value": "two",
    "start": 211,
    "end": 214
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 214,
    "end": 215
  },
  {
    "type": "String",
    "value": "\"z\"",
    "start": 216,
    "end": 219
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 220,
    "end": 221
  },
  {
    "type": "Identifier",
    "value": "keys",
    "start": 222,
    "end": 226
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 226,
    "end": 227
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Keys",
        "optional": false,
        "typeAnnotation": null,
        "start": 11,
        "end": 15
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Literal",
              "value": "",
              "raw": "\"\\u007f\"",
              "start": 18,
              "end": 26
            },
            "initializer": {
              "type": "Literal",
              "value": 127,
              "raw": "127",
              "start": 29,
              "end": 32
            },
            "computed": false,
            "start": 18,
            "end": 32
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Literal",
              "value": "\t",
              "raw": "\"\\t\"",
              "start": 34,
              "end": 38
            },
            "initializer": {
              "type": "Literal",
              "value": 9,
              "raw": "9",
              "start": 41,
              "end": 42
            },
            "computed": false,
            "start": 34,
            "end": 42
          }
        ],
        "start": 16,
        "end": 44
      },
      "const": true,
      "declare": false,
      "start": 0,
      "end": 44
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "three",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "z",
                  "raw": "\"z\"",
                  "start": 58,
                  "end": 61
                },
                "start": 58,
                "end": 61
              },
              "start": 56,
              "end": 61
            },
            "start": 51,
            "end": 61
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "Keys",
              "optional": false,
              "typeAnnotation": null,
              "start": 64,
              "end": 68
            },
            "property": {
              "type": "Literal",
              "value": "",
              "raw": "\"\\u007f\"",
              "start": 69,
              "end": 77
            },
            "optional": false,
            "computed": true,
            "start": 64,
            "end": 78
          },
          "definite": false,
          "start": 51,
          "end": 78
        }
      ],
      "declare": false,
      "start": 45,
      "end": 79
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Open",
        "optional": false,
        "typeAnnotation": null,
        "start": 85,
        "end": 89
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Literal",
              "value": "",
              "raw": "\"\\u007f\"",
              "start": 92,
              "end": 100
            },
            "initializer": {
              "type": "Literal",
              "value": "del",
              "raw": "\"del\"",
              "start": 103,
              "end": 108
            },
            "computed": false,
            "start": 92,
            "end": 108
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "other",
              "optional": false,
              "typeAnnotation": null,
              "start": 110,
              "end": 115
            },
            "initializer": {
              "type": "Literal",
              "value": "o",
              "raw": "\"o\"",
              "start": 118,
              "end": 121
            },
            "computed": false,
            "start": 110,
            "end": 121
          }
        ],
        "start": 90,
        "end": 123
      },
      "const": false,
      "declare": false,
      "start": 80,
      "end": 123
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "four",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "z",
                  "raw": "\"z\"",
                  "start": 136,
                  "end": 139
                },
                "start": 136,
                "end": 139
              },
              "start": 134,
              "end": 139
            },
            "start": 130,
            "end": 139
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "Open",
              "optional": false,
              "typeAnnotation": null,
              "start": 142,
              "end": 146
            },
            "property": {
              "type": "Literal",
              "value": "",
              "raw": "\"\\u007f\"",
              "start": 147,
              "end": 155
            },
            "optional": false,
            "computed": true,
            "start": 142,
            "end": 156
          },
          "definite": false,
          "start": 130,
          "end": 156
        }
      ],
      "declare": false,
      "start": 124,
      "end": 157
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "ns",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeLiteral",
                "members": [
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Literal",
                      "value": "",
                      "raw": "\"\\u007f\"",
                      "start": 178,
                      "end": 186
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeLiteral",
                        "members": [
                          {
                            "type": "TSPropertySignature",
                            "computed": false,
                            "optional": false,
                            "readonly": false,
                            "key": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "inner",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 190,
                              "end": 195
                            },
                            "typeAnnotation": {
                              "type": "TSTypeAnnotation",
                              "typeAnnotation": {
                                "type": "TSLiteralType",
                                "literal": {
                                  "type": "Literal",
                                  "value": 1,
                                  "raw": "1",
                                  "start": 197,
                                  "end": 198
                                },
                                "start": 197,
                                "end": 198
                              },
                              "start": 195,
                              "end": 198
                            },
                            "accessibility": null,
                            "static": false,
                            "start": 190,
                            "end": 198
                          }
                        ],
                        "start": 188,
                        "end": 200
                      },
                      "start": 186,
                      "end": 200
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 178,
                    "end": 200
                  }
                ],
                "start": 176,
                "end": 202
              },
              "start": 174,
              "end": 202
            },
            "start": 172,
            "end": 202
          },
          "init": null,
          "definite": false,
          "start": 172,
          "end": 202
        }
      ],
      "declare": true,
      "start": 158,
      "end": 203
    },
    {
      "type": "VariableDeclaration",
      "kind": "const",
      "declarations": [
        {
          "type": "VariableDeclarator",
          "id": {
            "type": "Identifier",
            "decorators": [],
            "name": "five",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "z",
                  "raw": "\"z\"",
                  "start": 216,
                  "end": 219
                },
                "start": 216,
                "end": 219
              },
              "start": 214,
              "end": 219
            },
            "start": 210,
            "end": 219
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "ns",
            "optional": false,
            "typeAnnotation": null,
            "start": 222,
            "end": 224
          },
          "definite": false,
          "start": 210,
          "end": 224
        }
      ],
      "declare": false,
      "start": 204,
      "end": 225
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 225
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "const",
    "start": 0,
    "end": 5
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 6,
    "end": 10
  },
  {
    "type": "Identifier",
    "value": "Keys",
    "start": 11,
    "end": 15
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 16,
    "end": 17
  },
  {
    "type": "String",
    "value": "\"\\u007f\"",
    "start": 18,
    "end": 26
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 27,
    "end": 28
  },
  {
    "type": "Numeric",
    "value": "127",
    "start": 29,
    "end": 32
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 32,
    "end": 33
  },
  {
    "type": "String",
    "value": "\"\\t\"",
    "start": 34,
    "end": 38
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 39,
    "end": 40
  },
  {
    "type": "Numeric",
    "value": "9",
    "start": 41,
    "end": 42
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 43,
    "end": 44
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 45,
    "end": 50
  },
  {
    "type": "Identifier",
    "value": "three",
    "start": 51,
    "end": 56
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 56,
    "end": 57
  },
  {
    "type": "String",
    "value": "\"z\"",
    "start": 58,
    "end": 61
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 62,
    "end": 63
  },
  {
    "type": "Identifier",
    "value": "Keys",
    "start": 64,
    "end": 68
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 68,
    "end": 69
  },
  {
    "type": "String",
    "value": "\"\\u007f\"",
    "start": 69,
    "end": 77
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 77,
    "end": 78
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 78,
    "end": 79
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 80,
    "end": 84
  },
  {
    "type": "Identifier",
    "value": "Open",
    "start": 85,
    "end": 89
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 90,
    "end": 91
  },
  {
    "type": "String",
    "value": "\"\\u007f\"",
    "start": 92,
    "end": 100
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 101,
    "end": 102
  },
  {
    "type": "String",
    "value": "\"del\"",
    "start": 103,
    "end": 108
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 108,
    "end": 109
  },
  {
    "type": "Identifier",
    "value": "other",
    "start": 110,
    "end": 115
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 116,
    "end": 117
  },
  {
    "type": "String",
    "value": "\"o\"",
    "start": 118,
    "end": 121
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 122,
    "end": 123
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 124,
    "end": 129
  },
  {
    "type": "Identifier",
    "value": "four",
    "start": 130,
    "end": 134
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 134,
    "end": 135
  },
  {
    "type": "String",
    "value": "\"z\"",
    "start": 136,
    "end": 139
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 140,
    "end": 141
  },
  {
    "type": "Identifier",
    "value": "Open",
    "start": 142,
    "end": 146
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 146,
    "end": 147
  },
  {
    "type": "String",
    "value": "\"\\u007f\"",
    "start": 147,
    "end": 155
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 155,
    "end": 156
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 156,
    "end": 157
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 158,
    "end": 165
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 166,
    "end": 171
  },
  {
    "type": "Identifier",
    "value": "ns",
    "start": 172,
    "end": 174
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 174,
    "end": 175
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 176,
    "end": 177
  },
  {
    "type": "String",
    "value": "\"\\u007f\"",
    "start": 178,
    "end": 186
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 186,
    "end": 187
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 188,
    "end": 189
  },
  {
    "type": "Identifier",
    "value": "inner",
    "start": 190,
    "end": 195
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 195,
    "end": 196
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 197,
    "end": 198
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 199,
    "end": 200
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 201,
    "end": 202
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 202,
    "end": 203
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 204,
    "end": 209
  },
  {
    "type": "Identifier",
    "value": "five",
    "start": 210,
    "end": 214
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 214,
    "end": 215
  },
  {
    "type": "String",
    "value": "\"z\"",
    "start": 216,
    "end": 219
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 220,
    "end": 221
  },
  {
    "type": "Identifier",
    "value": "ns",
    "start": 222,
    "end": 224
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 224,
    "end": 225
  }
]
```
