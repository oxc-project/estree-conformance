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
        "name": "N",
        "optional": false,
        "typeAnnotation": null,
        "start": 5,
        "end": 6
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 9,
              "end": 10
            },
            "initializer": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 13,
              "end": 14
            },
            "computed": false,
            "start": 9,
            "end": 14
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 16,
              "end": 17
            },
            "initializer": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 20,
              "end": 21
            },
            "computed": false,
            "start": 16,
            "end": 21
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "AliasA",
              "optional": false,
              "typeAnnotation": null,
              "start": 23,
              "end": 29
            },
            "initializer": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 32,
              "end": 33
            },
            "computed": false,
            "start": 23,
            "end": 33
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Negative",
              "optional": false,
              "typeAnnotation": null,
              "start": 35,
              "end": 43
            },
            "initializer": {
              "type": "UnaryExpression",
              "operator": "-",
              "argument": {
                "type": "Literal",
                "value": 2,
                "raw": "2",
                "start": 47,
                "end": 48
              },
              "prefix": true,
              "start": 46,
              "end": 48
            },
            "computed": false,
            "start": 35,
            "end": 48
          }
        ],
        "start": 7,
        "end": 50
      },
      "const": false,
      "declare": false,
      "start": 0,
      "end": 50
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "M",
        "optional": false,
        "typeAnnotation": null,
        "start": 56,
        "end": 57
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 60,
              "end": 61
            },
            "initializer": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 64,
              "end": 65
            },
            "computed": false,
            "start": 60,
            "end": 65
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 67,
              "end": 68
            },
            "initializer": {
              "type": "Literal",
              "value": 2,
              "raw": "2",
              "start": 71,
              "end": 72
            },
            "computed": false,
            "start": 67,
            "end": 72
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Negative",
              "optional": false,
              "typeAnnotation": null,
              "start": 74,
              "end": 82
            },
            "initializer": {
              "type": "UnaryExpression",
              "operator": "-",
              "argument": {
                "type": "Literal",
                "value": 2,
                "raw": "2",
                "start": 86,
                "end": 87
              },
              "prefix": true,
              "start": 85,
              "end": 87
            },
            "computed": false,
            "start": 74,
            "end": 87
          }
        ],
        "start": 58,
        "end": 89
      },
      "const": false,
      "declare": false,
      "start": 51,
      "end": 89
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "S",
        "optional": false,
        "typeAnnotation": null,
        "start": 95,
        "end": 96
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 99,
              "end": 100
            },
            "initializer": {
              "type": "Literal",
              "value": "a",
              "raw": "\"a\"",
              "start": 103,
              "end": 106
            },
            "computed": false,
            "start": 99,
            "end": 106
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 108,
              "end": 109
            },
            "initializer": {
              "type": "Literal",
              "value": "b",
              "raw": "\"b\"",
              "start": 112,
              "end": 115
            },
            "computed": false,
            "start": 108,
            "end": 115
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "AliasA",
              "optional": false,
              "typeAnnotation": null,
              "start": 117,
              "end": 123
            },
            "initializer": {
              "type": "Literal",
              "value": "a",
              "raw": "\"a\"",
              "start": 126,
              "end": 129
            },
            "computed": false,
            "start": 117,
            "end": 129
          }
        ],
        "start": 97,
        "end": 131
      },
      "const": false,
      "declare": false,
      "start": 90,
      "end": 131
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "T",
        "optional": false,
        "typeAnnotation": null,
        "start": 137,
        "end": 138
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 141,
              "end": 142
            },
            "initializer": {
              "type": "Literal",
              "value": "a",
              "raw": "\"a\"",
              "start": 145,
              "end": 148
            },
            "computed": false,
            "start": 141,
            "end": 148
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 150,
              "end": 151
            },
            "initializer": {
              "type": "Literal",
              "value": "c",
              "raw": "\"c\"",
              "start": 154,
              "end": 157
            },
            "computed": false,
            "start": 150,
            "end": 157
          }
        ],
        "start": 139,
        "end": 159
      },
      "const": false,
      "declare": false,
      "start": 132,
      "end": 159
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
            "name": "n",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "N",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 177,
                  "end": 178
                },
                "typeArguments": null,
                "start": 177,
                "end": 178
              },
              "start": 175,
              "end": 178
            },
            "start": 174,
            "end": 178
          },
          "init": null,
          "definite": false,
          "start": 174,
          "end": 178
        }
      ],
      "declare": true,
      "start": 160,
      "end": 179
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
            "name": "m",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "M",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 197,
                  "end": 198
                },
                "typeArguments": null,
                "start": 197,
                "end": 198
              },
              "start": 195,
              "end": 198
            },
            "start": 194,
            "end": 198
          },
          "init": null,
          "definite": false,
          "start": 194,
          "end": 198
        }
      ],
      "declare": true,
      "start": 180,
      "end": 199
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
            "name": "s",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "S",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 217,
                  "end": 218
                },
                "typeArguments": null,
                "start": 217,
                "end": 218
              },
              "start": 215,
              "end": 218
            },
            "start": 214,
            "end": 218
          },
          "init": null,
          "definite": false,
          "start": 214,
          "end": 218
        }
      ],
      "declare": true,
      "start": 200,
      "end": 219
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
            "name": "t",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 237,
                  "end": 238
                },
                "typeArguments": null,
                "start": 237,
                "end": 238
              },
              "start": 235,
              "end": 238
            },
            "start": 234,
            "end": 238
          },
          "init": null,
          "definite": false,
          "start": 234,
          "end": 238
        }
      ],
      "declare": true,
      "start": 220,
      "end": 239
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
            "name": "na",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "N",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 258,
                    "end": 259
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 260,
                    "end": 261
                  },
                  "start": 258,
                  "end": 261
                },
                "typeArguments": null,
                "start": 258,
                "end": 261
              },
              "start": 256,
              "end": 261
            },
            "start": 254,
            "end": 261
          },
          "init": null,
          "definite": false,
          "start": 254,
          "end": 261
        }
      ],
      "declare": true,
      "start": 240,
      "end": 262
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
            "name": "nb",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "N",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 281,
                    "end": 282
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "B",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 283,
                    "end": 284
                  },
                  "start": 281,
                  "end": 284
                },
                "typeArguments": null,
                "start": 281,
                "end": 284
              },
              "start": 279,
              "end": 284
            },
            "start": 277,
            "end": 284
          },
          "init": null,
          "definite": false,
          "start": 277,
          "end": 284
        }
      ],
      "declare": true,
      "start": 263,
      "end": 285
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
            "name": "sa",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "S",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 304,
                    "end": 305
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 306,
                    "end": 307
                  },
                  "start": 304,
                  "end": 307
                },
                "typeArguments": null,
                "start": 304,
                "end": 307
              },
              "start": 302,
              "end": 307
            },
            "start": 300,
            "end": 307
          },
          "init": null,
          "definite": false,
          "start": 300,
          "end": 307
        }
      ],
      "declare": true,
      "start": 286,
      "end": 308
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
            "name": "sb",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "S",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 327,
                    "end": 328
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "B",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 329,
                    "end": 330
                  },
                  "start": 327,
                  "end": 330
                },
                "typeArguments": null,
                "start": 327,
                "end": 330
              },
              "start": 325,
              "end": 330
            },
            "start": 323,
            "end": 330
          },
          "init": null,
          "definite": false,
          "start": 323,
          "end": 330
        }
      ],
      "declare": true,
      "start": 309,
      "end": 331
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "na",
          "optional": false,
          "typeAnnotation": null,
          "start": 336,
          "end": 338
        },
        "operator": "===",
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "nb",
          "optional": false,
          "typeAnnotation": null,
          "start": 343,
          "end": 345
        },
        "start": 336,
        "end": 345
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNeverKeyword",
                      "start": 358,
                      "end": 363
                    },
                    "start": 356,
                    "end": 363
                  },
                  "start": 355,
                  "end": 363
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "na",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 366,
                  "end": 368
                },
                "definite": false,
                "start": 355,
                "end": 368
              }
            ],
            "declare": false,
            "start": 349,
            "end": 369
          }
        ],
        "start": 347,
        "end": 371
      },
      "alternate": null,
      "start": 332,
      "end": 371
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "sa",
          "optional": false,
          "typeAnnotation": null,
          "start": 376,
          "end": 378
        },
        "operator": "===",
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "sb",
          "optional": false,
          "typeAnnotation": null,
          "start": 383,
          "end": 385
        },
        "start": 376,
        "end": 385
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNeverKeyword",
                      "start": 398,
                      "end": 403
                    },
                    "start": 396,
                    "end": 403
                  },
                  "start": 395,
                  "end": 403
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "sa",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 406,
                  "end": 408
                },
                "definite": false,
                "start": 395,
                "end": 408
              }
            ],
            "declare": false,
            "start": 389,
            "end": 409
          }
        ],
        "start": 387,
        "end": 411
      },
      "alternate": null,
      "start": 372,
      "end": 411
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "n",
          "optional": false,
          "typeAnnotation": null,
          "start": 416,
          "end": 417
        },
        "operator": "===",
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "m",
          "optional": false,
          "typeAnnotation": null,
          "start": 422,
          "end": 423
        },
        "start": 416,
        "end": 423
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 433,
                  "end": 434
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "n",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 437,
                  "end": 438
                },
                "definite": false,
                "start": 433,
                "end": 438
              }
            ],
            "declare": false,
            "start": 427,
            "end": 439
          }
        ],
        "start": 425,
        "end": 441
      },
      "alternate": null,
      "start": 412,
      "end": 441
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "s",
          "optional": false,
          "typeAnnotation": null,
          "start": 446,
          "end": 447
        },
        "operator": "===",
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "t",
          "optional": false,
          "typeAnnotation": null,
          "start": 452,
          "end": 453
        },
        "start": 446,
        "end": 453
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 463,
                  "end": 464
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "s",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 467,
                  "end": 468
                },
                "definite": false,
                "start": 463,
                "end": 468
              }
            ],
            "declare": false,
            "start": 457,
            "end": 469
          }
        ],
        "start": 455,
        "end": 471
      },
      "alternate": null,
      "start": 442,
      "end": 471
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "LogicalExpression",
        "left": {
          "type": "BinaryExpression",
          "left": {
            "type": "Identifier",
            "decorators": [],
            "name": "n",
            "optional": false,
            "typeAnnotation": null,
            "start": 476,
            "end": 477
          },
          "operator": "===",
          "right": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 482,
              "end": 483
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 484,
              "end": 485
            },
            "optional": false,
            "computed": false,
            "start": 482,
            "end": 485
          },
          "start": 476,
          "end": 485
        },
        "operator": "||",
        "right": {
          "type": "BinaryExpression",
          "left": {
            "type": "Identifier",
            "decorators": [],
            "name": "n",
            "optional": false,
            "typeAnnotation": null,
            "start": 489,
            "end": 490
          },
          "operator": "===",
          "right": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 495,
              "end": 496
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "AliasA",
              "optional": false,
              "typeAnnotation": null,
              "start": 497,
              "end": 503
            },
            "optional": false,
            "computed": false,
            "start": 495,
            "end": 503
          },
          "start": 489,
          "end": 503
        },
        "start": 476,
        "end": 503
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "N",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 516,
                          "end": 517
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "A",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 518,
                          "end": 519
                        },
                        "start": 516,
                        "end": 519
                      },
                      "typeArguments": null,
                      "start": 516,
                      "end": 519
                    },
                    "start": 514,
                    "end": 519
                  },
                  "start": 513,
                  "end": 519
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "n",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 522,
                  "end": 523
                },
                "definite": false,
                "start": 513,
                "end": 523
              }
            ],
            "declare": false,
            "start": 507,
            "end": 524
          }
        ],
        "start": 505,
        "end": 526
      },
      "alternate": null,
      "start": 472,
      "end": 526
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "LogicalExpression",
        "left": {
          "type": "BinaryExpression",
          "left": {
            "type": "Identifier",
            "decorators": [],
            "name": "s",
            "optional": false,
            "typeAnnotation": null,
            "start": 531,
            "end": 532
          },
          "operator": "===",
          "right": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 537,
              "end": 538
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 539,
              "end": 540
            },
            "optional": false,
            "computed": false,
            "start": 537,
            "end": 540
          },
          "start": 531,
          "end": 540
        },
        "operator": "||",
        "right": {
          "type": "BinaryExpression",
          "left": {
            "type": "Identifier",
            "decorators": [],
            "name": "s",
            "optional": false,
            "typeAnnotation": null,
            "start": 544,
            "end": 545
          },
          "operator": "===",
          "right": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 550,
              "end": 551
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "AliasA",
              "optional": false,
              "typeAnnotation": null,
              "start": 552,
              "end": 558
            },
            "optional": false,
            "computed": false,
            "start": 550,
            "end": 558
          },
          "start": 544,
          "end": 558
        },
        "start": 531,
        "end": 558
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "S",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 571,
                          "end": 572
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "A",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 573,
                          "end": 574
                        },
                        "start": 571,
                        "end": 574
                      },
                      "typeArguments": null,
                      "start": 571,
                      "end": 574
                    },
                    "start": 569,
                    "end": 574
                  },
                  "start": 568,
                  "end": 574
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "s",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 577,
                  "end": 578
                },
                "definite": false,
                "start": 568,
                "end": 578
              }
            ],
            "declare": false,
            "start": 562,
            "end": 579
          }
        ],
        "start": 560,
        "end": 581
      },
      "alternate": null,
      "start": 527,
      "end": 581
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
            "name": "n1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "N",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 592,
                    "end": 593
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 594,
                    "end": 595
                  },
                  "start": 592,
                  "end": 595
                },
                "typeArguments": null,
                "start": 592,
                "end": 595
              },
              "start": 590,
              "end": 595
            },
            "start": 588,
            "end": 595
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 598,
              "end": 599
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "AliasA",
              "optional": false,
              "typeAnnotation": null,
              "start": 600,
              "end": 606
            },
            "optional": false,
            "computed": false,
            "start": 598,
            "end": 606
          },
          "definite": false,
          "start": 588,
          "end": 606
        }
      ],
      "declare": false,
      "start": 582,
      "end": 607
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
            "name": "n2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "N",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 618,
                    "end": 619
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 620,
                    "end": 621
                  },
                  "start": 618,
                  "end": 621
                },
                "typeArguments": null,
                "start": 618,
                "end": 621
              },
              "start": 616,
              "end": 621
            },
            "start": 614,
            "end": 621
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 624,
              "end": 625
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 626,
              "end": 627
            },
            "optional": false,
            "computed": false,
            "start": 624,
            "end": 627
          },
          "definite": false,
          "start": 614,
          "end": 627
        }
      ],
      "declare": false,
      "start": 608,
      "end": 628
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
            "name": "s1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "S",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 639,
                    "end": 640
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 641,
                    "end": 642
                  },
                  "start": 639,
                  "end": 642
                },
                "typeArguments": null,
                "start": 639,
                "end": 642
              },
              "start": 637,
              "end": 642
            },
            "start": 635,
            "end": 642
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 645,
              "end": 646
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "AliasA",
              "optional": false,
              "typeAnnotation": null,
              "start": 647,
              "end": 653
            },
            "optional": false,
            "computed": false,
            "start": 645,
            "end": 653
          },
          "definite": false,
          "start": 635,
          "end": 653
        }
      ],
      "declare": false,
      "start": 629,
      "end": 654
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
            "name": "s2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "S",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 665,
                    "end": 666
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 667,
                    "end": 668
                  },
                  "start": 665,
                  "end": 668
                },
                "typeArguments": null,
                "start": 665,
                "end": 668
              },
              "start": 663,
              "end": 668
            },
            "start": 661,
            "end": 668
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 671,
              "end": 672
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 673,
              "end": 674
            },
            "optional": false,
            "computed": false,
            "start": 671,
            "end": 674
          },
          "definite": false,
          "start": 661,
          "end": 674
        }
      ],
      "declare": false,
      "start": 655,
      "end": 675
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
            "name": "n3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "N",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 686,
                    "end": 687
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 688,
                    "end": 689
                  },
                  "start": 686,
                  "end": 689
                },
                "typeArguments": null,
                "start": 686,
                "end": 689
              },
              "start": 684,
              "end": 689
            },
            "start": 682,
            "end": 689
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "M",
              "optional": false,
              "typeAnnotation": null,
              "start": 692,
              "end": 693
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 694,
              "end": 695
            },
            "optional": false,
            "computed": false,
            "start": 692,
            "end": 695
          },
          "definite": false,
          "start": 682,
          "end": 695
        }
      ],
      "declare": false,
      "start": 676,
      "end": 696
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
            "name": "s3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "S",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 707,
                    "end": 708
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 709,
                    "end": 710
                  },
                  "start": 707,
                  "end": 710
                },
                "typeArguments": null,
                "start": 707,
                "end": 710
              },
              "start": 705,
              "end": 710
            },
            "start": 703,
            "end": 710
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 713,
              "end": 714
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 715,
              "end": 716
            },
            "optional": false,
            "computed": false,
            "start": 713,
            "end": 716
          },
          "definite": false,
          "start": 703,
          "end": 716
        }
      ],
      "declare": false,
      "start": 697,
      "end": 717
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "L",
        "optional": false,
        "typeAnnotation": null,
        "start": 728,
        "end": 729
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "ExportNamedDeclaration",
            "declaration": {
              "type": "TSEnumDeclaration",
              "id": {
                "type": "Identifier",
                "decorators": [],
                "name": "E",
                "optional": false,
                "typeAnnotation": null,
                "start": 744,
                "end": 745
              },
              "body": {
                "type": "TSEnumBody",
                "members": [
                  {
                    "type": "TSEnumMember",
                    "id": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "A",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 748,
                      "end": 749
                    },
                    "initializer": {
                      "type": "Literal",
                      "value": 0,
                      "raw": "0",
                      "start": 752,
                      "end": 753
                    },
                    "computed": false,
                    "start": 748,
                    "end": 753
                  },
                  {
                    "type": "TSEnumMember",
                    "id": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "B",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 755,
                      "end": 756
                    },
                    "initializer": {
                      "type": "Literal",
                      "value": 1,
                      "raw": "1",
                      "start": 759,
                      "end": 760
                    },
                    "computed": false,
                    "start": 755,
                    "end": 760
                  }
                ],
                "start": 746,
                "end": 762
              },
              "const": false,
              "declare": false,
              "start": 739,
              "end": 762
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 732,
            "end": 762
          }
        ],
        "start": 730,
        "end": 764
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 718,
      "end": 764
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R",
        "optional": false,
        "typeAnnotation": null,
        "start": 775,
        "end": 776
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "ExportNamedDeclaration",
            "declaration": {
              "type": "TSEnumDeclaration",
              "id": {
                "type": "Identifier",
                "decorators": [],
                "name": "E",
                "optional": false,
                "typeAnnotation": null,
                "start": 791,
                "end": 792
              },
              "body": {
                "type": "TSEnumBody",
                "members": [
                  {
                    "type": "TSEnumMember",
                    "id": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "A",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 795,
                      "end": 796
                    },
                    "initializer": {
                      "type": "Literal",
                      "value": 0,
                      "raw": "0",
                      "start": 799,
                      "end": 800
                    },
                    "computed": false,
                    "start": 795,
                    "end": 800
                  },
                  {
                    "type": "TSEnumMember",
                    "id": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "B",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 802,
                      "end": 803
                    },
                    "initializer": {
                      "type": "Literal",
                      "value": 1,
                      "raw": "1",
                      "start": 806,
                      "end": 807
                    },
                    "computed": false,
                    "start": 802,
                    "end": 807
                  },
                  {
                    "type": "TSEnumMember",
                    "id": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "C",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 809,
                      "end": 810
                    },
                    "initializer": {
                      "type": "Literal",
                      "value": 2,
                      "raw": "2",
                      "start": 813,
                      "end": 814
                    },
                    "computed": false,
                    "start": 809,
                    "end": 814
                  }
                ],
                "start": 793,
                "end": 816
              },
              "const": false,
              "declare": false,
              "start": 786,
              "end": 816
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 779,
            "end": 816
          }
        ],
        "start": 777,
        "end": 818
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 765,
      "end": 818
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "W",
        "optional": false,
        "typeAnnotation": null,
        "start": 829,
        "end": 830
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "ExportNamedDeclaration",
            "declaration": {
              "type": "TSEnumDeclaration",
              "id": {
                "type": "Identifier",
                "decorators": [],
                "name": "E",
                "optional": false,
                "typeAnnotation": null,
                "start": 845,
                "end": 846
              },
              "body": {
                "type": "TSEnumBody",
                "members": [
                  {
                    "type": "TSEnumMember",
                    "id": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "A",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 849,
                      "end": 850
                    },
                    "initializer": {
                      "type": "Literal",
                      "value": 0,
                      "raw": "0",
                      "start": 853,
                      "end": 854
                    },
                    "computed": false,
                    "start": 849,
                    "end": 854
                  },
                  {
                    "type": "TSEnumMember",
                    "id": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "B",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 856,
                      "end": 857
                    },
                    "initializer": {
                      "type": "Literal",
                      "value": 3,
                      "raw": "3",
                      "start": 860,
                      "end": 861
                    },
                    "computed": false,
                    "start": 856,
                    "end": 861
                  }
                ],
                "start": 847,
                "end": 863
              },
              "const": false,
              "declare": false,
              "start": 840,
              "end": 863
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 833,
            "end": 863
          }
        ],
        "start": 831,
        "end": 865
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 819,
      "end": 865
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
            "name": "l",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "TSQualifiedName",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "L",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 883,
                      "end": 884
                    },
                    "right": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 885,
                      "end": 886
                    },
                    "start": 883,
                    "end": 886
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 887,
                    "end": 888
                  },
                  "start": 883,
                  "end": 888
                },
                "typeArguments": null,
                "start": 883,
                "end": 888
              },
              "start": 881,
              "end": 888
            },
            "start": 880,
            "end": 888
          },
          "init": null,
          "definite": false,
          "start": 880,
          "end": 888
        }
      ],
      "declare": true,
      "start": 866,
      "end": 889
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
            "name": "r",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "TSQualifiedName",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "R",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 907,
                      "end": 908
                    },
                    "right": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 909,
                      "end": 910
                    },
                    "start": 907,
                    "end": 910
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 911,
                    "end": 912
                  },
                  "start": 907,
                  "end": 912
                },
                "typeArguments": null,
                "start": 907,
                "end": 912
              },
              "start": 905,
              "end": 912
            },
            "start": 904,
            "end": 912
          },
          "init": null,
          "definite": false,
          "start": 904,
          "end": 912
        }
      ],
      "declare": true,
      "start": 890,
      "end": 913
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
            "name": "w",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "TSQualifiedName",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "W",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 931,
                      "end": 932
                    },
                    "right": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 933,
                      "end": 934
                    },
                    "start": 931,
                    "end": 934
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 935,
                    "end": 936
                  },
                  "start": 931,
                  "end": 936
                },
                "typeArguments": null,
                "start": 931,
                "end": 936
              },
              "start": 929,
              "end": 936
            },
            "start": 928,
            "end": 936
          },
          "init": null,
          "definite": false,
          "start": 928,
          "end": 936
        }
      ],
      "declare": true,
      "start": 914,
      "end": 937
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "l",
          "optional": false,
          "typeAnnotation": null,
          "start": 942,
          "end": 943
        },
        "operator": "===",
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "r",
          "optional": false,
          "typeAnnotation": null,
          "start": 948,
          "end": 949
        },
        "start": 942,
        "end": 949
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 959,
                  "end": 960
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "l",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 963,
                  "end": 964
                },
                "definite": false,
                "start": 959,
                "end": 964
              }
            ],
            "declare": false,
            "start": 953,
            "end": 965
          }
        ],
        "start": 951,
        "end": 967
      },
      "alternate": null,
      "start": 938,
      "end": 967
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "l",
          "optional": false,
          "typeAnnotation": null,
          "start": 972,
          "end": 973
        },
        "operator": "===",
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "w",
          "optional": false,
          "typeAnnotation": null,
          "start": 978,
          "end": 979
        },
        "start": 972,
        "end": 979
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 989,
                  "end": 990
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "l",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 993,
                  "end": 994
                },
                "definite": false,
                "start": 989,
                "end": 994
              }
            ],
            "declare": false,
            "start": 983,
            "end": 995
          }
        ],
        "start": 981,
        "end": 997
      },
      "alternate": null,
      "start": 968,
      "end": 997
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
            "name": "lr",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "TSQualifiedName",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "R",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1008,
                      "end": 1009
                    },
                    "right": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1010,
                      "end": 1011
                    },
                    "start": 1008,
                    "end": 1011
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1012,
                    "end": 1013
                  },
                  "start": 1008,
                  "end": 1013
                },
                "typeArguments": null,
                "start": 1008,
                "end": 1013
              },
              "start": 1006,
              "end": 1013
            },
            "start": 1004,
            "end": 1013
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "l",
            "optional": false,
            "typeAnnotation": null,
            "start": 1016,
            "end": 1017
          },
          "definite": false,
          "start": 1004,
          "end": 1017
        }
      ],
      "declare": false,
      "start": 998,
      "end": 1018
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
            "name": "rl",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "TSQualifiedName",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "L",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1029,
                      "end": 1030
                    },
                    "right": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1031,
                      "end": 1032
                    },
                    "start": 1029,
                    "end": 1032
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1033,
                    "end": 1034
                  },
                  "start": 1029,
                  "end": 1034
                },
                "typeArguments": null,
                "start": 1029,
                "end": 1034
              },
              "start": 1027,
              "end": 1034
            },
            "start": 1025,
            "end": 1034
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "r",
            "optional": false,
            "typeAnnotation": null,
            "start": 1037,
            "end": 1038
          },
          "definite": false,
          "start": 1025,
          "end": 1038
        }
      ],
      "declare": false,
      "start": 1019,
      "end": 1039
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
            "name": "lw",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "TSQualifiedName",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "W",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1050,
                      "end": 1051
                    },
                    "right": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1052,
                      "end": 1053
                    },
                    "start": 1050,
                    "end": 1053
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1054,
                    "end": 1055
                  },
                  "start": 1050,
                  "end": 1055
                },
                "typeArguments": null,
                "start": 1050,
                "end": 1055
              },
              "start": 1048,
              "end": 1055
            },
            "start": 1046,
            "end": 1055
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "l",
            "optional": false,
            "typeAnnotation": null,
            "start": 1058,
            "end": 1059
          },
          "definite": false,
          "start": 1046,
          "end": 1059
        }
      ],
      "declare": false,
      "start": 1040,
      "end": 1060
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Ambient",
        "optional": false,
        "typeAnnotation": null,
        "start": 1074,
        "end": 1081
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 1084,
              "end": 1085
            },
            "initializer": null,
            "computed": false,
            "start": 1084,
            "end": 1085
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 1087,
              "end": 1088
            },
            "initializer": null,
            "computed": false,
            "start": 1087,
            "end": 1088
          }
        ],
        "start": 1082,
        "end": 1090
      },
      "const": false,
      "declare": true,
      "start": 1061,
      "end": 1090
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Computed",
        "optional": false,
        "typeAnnotation": null,
        "start": 1096,
        "end": 1104
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 1107,
              "end": 1108
            },
            "initializer": {
              "type": "CallExpression",
              "callee": {
                "type": "MemberExpression",
                "object": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Math",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1111,
                  "end": 1115
                },
                "property": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "random",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1116,
                  "end": 1122
                },
                "optional": false,
                "computed": false,
                "start": 1111,
                "end": 1122
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 1111,
              "end": 1124
            },
            "computed": false,
            "start": 1107,
            "end": 1124
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 1126,
              "end": 1127
            },
            "initializer": {
              "type": "CallExpression",
              "callee": {
                "type": "MemberExpression",
                "object": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Math",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1130,
                  "end": 1134
                },
                "property": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "random",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1135,
                  "end": 1141
                },
                "optional": false,
                "computed": false,
                "start": 1130,
                "end": 1141
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 1130,
              "end": 1143
            },
            "computed": false,
            "start": 1126,
            "end": 1143
          }
        ],
        "start": 1105,
        "end": 1145
      },
      "const": false,
      "declare": false,
      "start": 1091,
      "end": 1145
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
            "name": "ambient",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Ambient",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1169,
                  "end": 1176
                },
                "typeArguments": null,
                "start": 1169,
                "end": 1176
              },
              "start": 1167,
              "end": 1176
            },
            "start": 1160,
            "end": 1176
          },
          "init": null,
          "definite": false,
          "start": 1160,
          "end": 1176
        }
      ],
      "declare": true,
      "start": 1146,
      "end": 1177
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
            "name": "computed",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Computed",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1202,
                  "end": 1210
                },
                "typeArguments": null,
                "start": 1202,
                "end": 1210
              },
              "start": 1200,
              "end": 1210
            },
            "start": 1192,
            "end": 1210
          },
          "init": null,
          "definite": false,
          "start": 1192,
          "end": 1210
        }
      ],
      "declare": true,
      "start": 1178,
      "end": 1211
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "ambient",
          "optional": false,
          "typeAnnotation": null,
          "start": 1216,
          "end": 1223
        },
        "operator": "===",
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "computed",
          "optional": false,
          "typeAnnotation": null,
          "start": 1228,
          "end": 1236
        },
        "start": 1216,
        "end": 1236
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1246,
                  "end": 1247
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ambient",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1250,
                  "end": 1257
                },
                "definite": false,
                "start": 1246,
                "end": 1257
              }
            ],
            "declare": false,
            "start": 1240,
            "end": 1258
          }
        ],
        "start": 1238,
        "end": 1260
      },
      "alternate": null,
      "start": 1212,
      "end": 1260
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "computed",
          "optional": false,
          "typeAnnotation": null,
          "start": 1265,
          "end": 1273
        },
        "operator": "===",
        "right": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Computed",
            "optional": false,
            "typeAnnotation": null,
            "start": 1278,
            "end": 1286
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "A",
            "optional": false,
            "typeAnnotation": null,
            "start": 1287,
            "end": 1288
          },
          "optional": false,
          "computed": false,
          "start": 1278,
          "end": 1288
        },
        "start": 1265,
        "end": 1288
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Computed",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1301,
                          "end": 1309
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "A",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1310,
                          "end": 1311
                        },
                        "start": 1301,
                        "end": 1311
                      },
                      "typeArguments": null,
                      "start": 1301,
                      "end": 1311
                    },
                    "start": 1299,
                    "end": 1311
                  },
                  "start": 1298,
                  "end": 1311
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "computed",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1314,
                  "end": 1322
                },
                "definite": false,
                "start": 1298,
                "end": 1322
              }
            ],
            "declare": false,
            "start": 1292,
            "end": 1323
          }
        ],
        "start": 1290,
        "end": 1325
      },
      "alternate": null,
      "start": 1261,
      "end": 1325
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "A",
        "optional": false,
        "typeAnnotation": null,
        "start": 1331,
        "end": 1332
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "TSQualifiedName",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 1335,
              "end": 1336
            },
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 1337,
              "end": 1338
            },
            "start": 1335,
            "end": 1338
          },
          "typeArguments": null,
          "start": 1335,
          "end": 1338
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "TSQualifiedName",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 1347,
              "end": 1348
            },
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 1349,
              "end": 1350
            },
            "start": 1347,
            "end": 1350
          },
          "typeArguments": null,
          "start": 1347,
          "end": 1350
        },
        "trueType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": true,
            "raw": "true",
            "start": 1353,
            "end": 1357
          },
          "start": 1353,
          "end": 1357
        },
        "falseType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": false,
            "raw": "false",
            "start": 1360,
            "end": 1365
          },
          "start": 1360,
          "end": 1365
        },
        "start": 1335,
        "end": 1365
      },
      "declare": false,
      "start": 1326,
      "end": 1366
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "B",
        "optional": false,
        "typeAnnotation": null,
        "start": 1372,
        "end": 1373
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "TSQualifiedName",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 1376,
              "end": 1377
            },
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 1378,
              "end": 1379
            },
            "start": 1376,
            "end": 1379
          },
          "typeArguments": null,
          "start": 1376,
          "end": 1379
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "TSQualifiedName",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "N",
              "optional": false,
              "typeAnnotation": null,
              "start": 1388,
              "end": 1389
            },
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "AliasA",
              "optional": false,
              "typeAnnotation": null,
              "start": 1390,
              "end": 1396
            },
            "start": 1388,
            "end": 1396
          },
          "typeArguments": null,
          "start": 1388,
          "end": 1396
        },
        "trueType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": true,
            "raw": "true",
            "start": 1399,
            "end": 1403
          },
          "start": 1399,
          "end": 1403
        },
        "falseType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": false,
            "raw": "false",
            "start": 1406,
            "end": 1411
          },
          "start": 1406,
          "end": 1411
        },
        "start": 1376,
        "end": 1411
      },
      "declare": false,
      "start": 1367,
      "end": 1412
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "C",
        "optional": false,
        "typeAnnotation": null,
        "start": 1418,
        "end": 1419
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "TSQualifiedName",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 1422,
              "end": 1423
            },
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "A",
              "optional": false,
              "typeAnnotation": null,
              "start": 1424,
              "end": 1425
            },
            "start": 1422,
            "end": 1425
          },
          "typeArguments": null,
          "start": 1422,
          "end": 1425
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "TSQualifiedName",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "S",
              "optional": false,
              "typeAnnotation": null,
              "start": 1434,
              "end": 1435
            },
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 1436,
              "end": 1437
            },
            "start": 1434,
            "end": 1437
          },
          "typeArguments": null,
          "start": 1434,
          "end": 1437
        },
        "trueType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": true,
            "raw": "true",
            "start": 1440,
            "end": 1444
          },
          "start": 1440,
          "end": 1444
        },
        "falseType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": false,
            "raw": "false",
            "start": 1447,
            "end": 1452
          },
          "start": 1447,
          "end": 1452
        },
        "start": 1422,
        "end": 1452
      },
      "declare": false,
      "start": 1413,
      "end": 1453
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
            "name": "a",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "A",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1463,
                  "end": 1464
                },
                "typeArguments": null,
                "start": 1463,
                "end": 1464
              },
              "start": 1461,
              "end": 1464
            },
            "start": 1460,
            "end": 1464
          },
          "init": {
            "type": "Literal",
            "value": false,
            "raw": "false",
            "start": 1467,
            "end": 1472
          },
          "definite": false,
          "start": 1460,
          "end": 1472
        }
      ],
      "declare": false,
      "start": 1454,
      "end": 1473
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
            "name": "b",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "B",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1483,
                  "end": 1484
                },
                "typeArguments": null,
                "start": 1483,
                "end": 1484
              },
              "start": 1481,
              "end": 1484
            },
            "start": 1480,
            "end": 1484
          },
          "init": {
            "type": "Literal",
            "value": true,
            "raw": "true",
            "start": 1487,
            "end": 1491
          },
          "definite": false,
          "start": 1480,
          "end": 1491
        }
      ],
      "declare": false,
      "start": 1474,
      "end": 1492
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
            "name": "c",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "C",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1502,
                  "end": 1503
                },
                "typeArguments": null,
                "start": 1502,
                "end": 1503
              },
              "start": 1500,
              "end": 1503
            },
            "start": 1499,
            "end": 1503
          },
          "init": {
            "type": "Literal",
            "value": false,
            "raw": "false",
            "start": 1506,
            "end": 1511
          },
          "definite": false,
          "start": 1499,
          "end": 1511
        }
      ],
      "declare": false,
      "start": 1493,
      "end": 1512
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Edge",
        "optional": false,
        "typeAnnotation": null,
        "start": 1518,
        "end": 1522
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "NaNValue",
              "optional": false,
              "typeAnnotation": null,
              "start": 1525,
              "end": 1533
            },
            "initializer": {
              "type": "BinaryExpression",
              "left": {
                "type": "Literal",
                "value": 0,
                "raw": "0",
                "start": 1536,
                "end": 1537
              },
              "operator": "/",
              "right": {
                "type": "Literal",
                "value": 0,
                "raw": "0",
                "start": 1540,
                "end": 1541
              },
              "start": 1536,
              "end": 1541
            },
            "computed": false,
            "start": 1525,
            "end": 1541
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "InfinityValue",
              "optional": false,
              "typeAnnotation": null,
              "start": 1543,
              "end": 1556
            },
            "initializer": {
              "type": "BinaryExpression",
              "left": {
                "type": "Literal",
                "value": 1,
                "raw": "1",
                "start": 1559,
                "end": 1560
              },
              "operator": "/",
              "right": {
                "type": "Literal",
                "value": 0,
                "raw": "0",
                "start": 1563,
                "end": 1564
              },
              "start": 1559,
              "end": 1564
            },
            "computed": false,
            "start": 1543,
            "end": 1564
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Zero",
              "optional": false,
              "typeAnnotation": null,
              "start": 1566,
              "end": 1570
            },
            "initializer": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 1573,
              "end": 1574
            },
            "computed": false,
            "start": 1566,
            "end": 1574
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "MinusZero",
              "optional": false,
              "typeAnnotation": null,
              "start": 1576,
              "end": 1585
            },
            "initializer": {
              "type": "UnaryExpression",
              "operator": "-",
              "argument": {
                "type": "Literal",
                "value": 0,
                "raw": "0",
                "start": 1589,
                "end": 1590
              },
              "prefix": true,
              "start": 1588,
              "end": 1590
            },
            "computed": false,
            "start": 1576,
            "end": 1590
          }
        ],
        "start": 1523,
        "end": 1592
      },
      "const": false,
      "declare": false,
      "start": 1513,
      "end": 1592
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
            "name": "edge",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Edge",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1613,
                  "end": 1617
                },
                "typeArguments": null,
                "start": 1613,
                "end": 1617
              },
              "start": 1611,
              "end": 1617
            },
            "start": 1607,
            "end": 1617
          },
          "init": null,
          "definite": false,
          "start": 1607,
          "end": 1617
        }
      ],
      "declare": true,
      "start": 1593,
      "end": 1618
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
            "name": "nan",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "TSQualifiedName",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Edge",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1638,
                    "end": 1642
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "NaNValue",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1643,
                    "end": 1651
                  },
                  "start": 1638,
                  "end": 1651
                },
                "typeArguments": null,
                "start": 1638,
                "end": 1651
              },
              "start": 1636,
              "end": 1651
            },
            "start": 1633,
            "end": 1651
          },
          "init": null,
          "definite": false,
          "start": 1633,
          "end": 1651
        }
      ],
      "declare": true,
      "start": 1619,
      "end": 1652
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "nan",
          "optional": false,
          "typeAnnotation": null,
          "start": 1657,
          "end": 1660
        },
        "operator": "===",
        "right": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Edge",
            "optional": false,
            "typeAnnotation": null,
            "start": 1665,
            "end": 1669
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "NaNValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 1670,
            "end": 1678
          },
          "optional": false,
          "computed": false,
          "start": 1665,
          "end": 1678
        },
        "start": 1657,
        "end": 1678
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Edge",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1691,
                          "end": 1695
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "NaNValue",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1696,
                          "end": 1704
                        },
                        "start": 1691,
                        "end": 1704
                      },
                      "typeArguments": null,
                      "start": 1691,
                      "end": 1704
                    },
                    "start": 1689,
                    "end": 1704
                  },
                  "start": 1688,
                  "end": 1704
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "nan",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1707,
                  "end": 1710
                },
                "definite": false,
                "start": 1688,
                "end": 1710
              }
            ],
            "declare": false,
            "start": 1682,
            "end": 1711
          }
        ],
        "start": 1680,
        "end": 1713
      },
      "alternate": null,
      "start": 1653,
      "end": 1713
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "edge",
          "optional": false,
          "typeAnnotation": null,
          "start": 1718,
          "end": 1722
        },
        "operator": "===",
        "right": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Edge",
            "optional": false,
            "typeAnnotation": null,
            "start": 1727,
            "end": 1731
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "NaNValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 1732,
            "end": 1740
          },
          "optional": false,
          "computed": false,
          "start": 1727,
          "end": 1740
        },
        "start": 1718,
        "end": 1740
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Edge",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1753,
                          "end": 1757
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "NaNValue",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1758,
                          "end": 1766
                        },
                        "start": 1753,
                        "end": 1766
                      },
                      "typeArguments": null,
                      "start": 1753,
                      "end": 1766
                    },
                    "start": 1751,
                    "end": 1766
                  },
                  "start": 1750,
                  "end": 1766
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "edge",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1769,
                  "end": 1773
                },
                "definite": false,
                "start": 1750,
                "end": 1773
              }
            ],
            "declare": false,
            "start": 1744,
            "end": 1774
          }
        ],
        "start": 1742,
        "end": 1776
      },
      "alternate": null,
      "start": 1714,
      "end": 1776
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "BinaryExpression",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "edge",
          "optional": false,
          "typeAnnotation": null,
          "start": 1781,
          "end": 1785
        },
        "operator": "===",
        "right": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Edge",
            "optional": false,
            "typeAnnotation": null,
            "start": 1790,
            "end": 1794
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "InfinityValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 1795,
            "end": 1808
          },
          "optional": false,
          "computed": false,
          "start": 1790,
          "end": 1808
        },
        "start": 1781,
        "end": 1808
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Edge",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1821,
                          "end": 1825
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "InfinityValue",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1826,
                          "end": 1839
                        },
                        "start": 1821,
                        "end": 1839
                      },
                      "typeArguments": null,
                      "start": 1821,
                      "end": 1839
                    },
                    "start": 1819,
                    "end": 1839
                  },
                  "start": 1818,
                  "end": 1839
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "edge",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1842,
                  "end": 1846
                },
                "definite": false,
                "start": 1818,
                "end": 1846
              }
            ],
            "declare": false,
            "start": 1812,
            "end": 1847
          }
        ],
        "start": 1810,
        "end": 1849
      },
      "alternate": null,
      "start": 1777,
      "end": 1849
    },
    {
      "type": "IfStatement",
      "test": {
        "type": "LogicalExpression",
        "left": {
          "type": "BinaryExpression",
          "left": {
            "type": "Identifier",
            "decorators": [],
            "name": "edge",
            "optional": false,
            "typeAnnotation": null,
            "start": 1854,
            "end": 1858
          },
          "operator": "===",
          "right": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "Edge",
              "optional": false,
              "typeAnnotation": null,
              "start": 1863,
              "end": 1867
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "Zero",
              "optional": false,
              "typeAnnotation": null,
              "start": 1868,
              "end": 1872
            },
            "optional": false,
            "computed": false,
            "start": 1863,
            "end": 1872
          },
          "start": 1854,
          "end": 1872
        },
        "operator": "||",
        "right": {
          "type": "BinaryExpression",
          "left": {
            "type": "Identifier",
            "decorators": [],
            "name": "edge",
            "optional": false,
            "typeAnnotation": null,
            "start": 1876,
            "end": 1880
          },
          "operator": "===",
          "right": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "Edge",
              "optional": false,
              "typeAnnotation": null,
              "start": 1885,
              "end": 1889
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "MinusZero",
              "optional": false,
              "typeAnnotation": null,
              "start": 1890,
              "end": 1899
            },
            "optional": false,
            "computed": false,
            "start": 1885,
            "end": 1899
          },
          "start": 1876,
          "end": 1899
        },
        "start": 1854,
        "end": 1899
      },
      "consequent": {
        "type": "BlockStatement",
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
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Edge",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1912,
                          "end": 1916
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Zero",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1917,
                          "end": 1921
                        },
                        "start": 1912,
                        "end": 1921
                      },
                      "typeArguments": null,
                      "start": 1912,
                      "end": 1921
                    },
                    "start": 1910,
                    "end": 1921
                  },
                  "start": 1909,
                  "end": 1921
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "edge",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1924,
                  "end": 1928
                },
                "definite": false,
                "start": 1909,
                "end": 1928
              }
            ],
            "declare": false,
            "start": 1903,
            "end": 1929
          }
        ],
        "start": 1901,
        "end": 1931
      },
      "alternate": null,
      "start": 1850,
      "end": 1931
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 1931
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "enum",
    "start": 0,
    "end": 4
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 5,
    "end": 6
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 9,
    "end": 10
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 11,
    "end": 12
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 13,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 16,
    "end": 17
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 18,
    "end": 19
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 20,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 21,
    "end": 22
  },
  {
    "type": "Identifier",
    "value": "AliasA",
    "start": 23,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 30,
    "end": 31
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 32,
    "end": 33
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 33,
    "end": 34
  },
  {
    "type": "Identifier",
    "value": "Negative",
    "start": 35,
    "end": 43
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 44,
    "end": 45
  },
  {
    "type": "Punctuator",
    "value": "-",
    "start": 46,
    "end": 47
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 47,
    "end": 48
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 49,
    "end": 50
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 51,
    "end": 55
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 56,
    "end": 57
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 58,
    "end": 59
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 60,
    "end": 61
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 62,
    "end": 63
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 64,
    "end": 65
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 65,
    "end": 66
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 67,
    "end": 68
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 69,
    "end": 70
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 71,
    "end": 72
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 72,
    "end": 73
  },
  {
    "type": "Identifier",
    "value": "Negative",
    "start": 74,
    "end": 82
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 83,
    "end": 84
  },
  {
    "type": "Punctuator",
    "value": "-",
    "start": 85,
    "end": 86
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 86,
    "end": 87
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 88,
    "end": 89
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 90,
    "end": 94
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 95,
    "end": 96
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 97,
    "end": 98
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 99,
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
    "value": "\"a\"",
    "start": 103,
    "end": 106
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 106,
    "end": 107
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 108,
    "end": 109
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 110,
    "end": 111
  },
  {
    "type": "String",
    "value": "\"b\"",
    "start": 112,
    "end": 115
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 115,
    "end": 116
  },
  {
    "type": "Identifier",
    "value": "AliasA",
    "start": 117,
    "end": 123
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 124,
    "end": 125
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 126,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 130,
    "end": 131
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 132,
    "end": 136
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 137,
    "end": 138
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 139,
    "end": 140
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 141,
    "end": 142
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 143,
    "end": 144
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 145,
    "end": 148
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 148,
    "end": 149
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 150,
    "end": 151
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 152,
    "end": 153
  },
  {
    "type": "String",
    "value": "\"c\"",
    "start": 154,
    "end": 157
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 158,
    "end": 159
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
    "value": "n",
    "start": 174,
    "end": 175
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 175,
    "end": 176
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 177,
    "end": 178
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 178,
    "end": 179
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 180,
    "end": 187
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 188,
    "end": 193
  },
  {
    "type": "Identifier",
    "value": "m",
    "start": 194,
    "end": 195
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 195,
    "end": 196
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 197,
    "end": 198
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 198,
    "end": 199
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 200,
    "end": 207
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 208,
    "end": 213
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 214,
    "end": 215
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 215,
    "end": 216
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 217,
    "end": 218
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 218,
    "end": 219
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 220,
    "end": 227
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 228,
    "end": 233
  },
  {
    "type": "Identifier",
    "value": "t",
    "start": 234,
    "end": 235
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 235,
    "end": 236
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 237,
    "end": 238
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 238,
    "end": 239
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 240,
    "end": 247
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 248,
    "end": 253
  },
  {
    "type": "Identifier",
    "value": "na",
    "start": 254,
    "end": 256
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 256,
    "end": 257
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 258,
    "end": 259
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 259,
    "end": 260
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 260,
    "end": 261
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 261,
    "end": 262
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 263,
    "end": 270
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 271,
    "end": 276
  },
  {
    "type": "Identifier",
    "value": "nb",
    "start": 277,
    "end": 279
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 279,
    "end": 280
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 281,
    "end": 282
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 282,
    "end": 283
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 283,
    "end": 284
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 284,
    "end": 285
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 286,
    "end": 293
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 294,
    "end": 299
  },
  {
    "type": "Identifier",
    "value": "sa",
    "start": 300,
    "end": 302
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 302,
    "end": 303
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 304,
    "end": 305
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 305,
    "end": 306
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 306,
    "end": 307
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 307,
    "end": 308
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 309,
    "end": 316
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 317,
    "end": 322
  },
  {
    "type": "Identifier",
    "value": "sb",
    "start": 323,
    "end": 325
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 325,
    "end": 326
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 327,
    "end": 328
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 328,
    "end": 329
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 329,
    "end": 330
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 330,
    "end": 331
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 332,
    "end": 334
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 335,
    "end": 336
  },
  {
    "type": "Identifier",
    "value": "na",
    "start": 336,
    "end": 338
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 339,
    "end": 342
  },
  {
    "type": "Identifier",
    "value": "nb",
    "start": 343,
    "end": 345
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 345,
    "end": 346
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 347,
    "end": 348
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 349,
    "end": 354
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 355,
    "end": 356
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 356,
    "end": 357
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 358,
    "end": 363
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 364,
    "end": 365
  },
  {
    "type": "Identifier",
    "value": "na",
    "start": 366,
    "end": 368
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 368,
    "end": 369
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 370,
    "end": 371
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 372,
    "end": 374
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 375,
    "end": 376
  },
  {
    "type": "Identifier",
    "value": "sa",
    "start": 376,
    "end": 378
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 379,
    "end": 382
  },
  {
    "type": "Identifier",
    "value": "sb",
    "start": 383,
    "end": 385
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 385,
    "end": 386
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 387,
    "end": 388
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 389,
    "end": 394
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 395,
    "end": 396
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 396,
    "end": 397
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 398,
    "end": 403
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 404,
    "end": 405
  },
  {
    "type": "Identifier",
    "value": "sa",
    "start": 406,
    "end": 408
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 408,
    "end": 409
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 410,
    "end": 411
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 412,
    "end": 414
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 415,
    "end": 416
  },
  {
    "type": "Identifier",
    "value": "n",
    "start": 416,
    "end": 417
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 418,
    "end": 421
  },
  {
    "type": "Identifier",
    "value": "m",
    "start": 422,
    "end": 423
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 423,
    "end": 424
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 425,
    "end": 426
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 427,
    "end": 432
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 433,
    "end": 434
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 435,
    "end": 436
  },
  {
    "type": "Identifier",
    "value": "n",
    "start": 437,
    "end": 438
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 438,
    "end": 439
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 440,
    "end": 441
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 442,
    "end": 444
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 445,
    "end": 446
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 446,
    "end": 447
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 448,
    "end": 451
  },
  {
    "type": "Identifier",
    "value": "t",
    "start": 452,
    "end": 453
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 453,
    "end": 454
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 455,
    "end": 456
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 457,
    "end": 462
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 463,
    "end": 464
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 465,
    "end": 466
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 467,
    "end": 468
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 468,
    "end": 469
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 470,
    "end": 471
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 472,
    "end": 474
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 475,
    "end": 476
  },
  {
    "type": "Identifier",
    "value": "n",
    "start": 476,
    "end": 477
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 478,
    "end": 481
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 482,
    "end": 483
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 483,
    "end": 484
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 484,
    "end": 485
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 486,
    "end": 488
  },
  {
    "type": "Identifier",
    "value": "n",
    "start": 489,
    "end": 490
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 491,
    "end": 494
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 495,
    "end": 496
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 496,
    "end": 497
  },
  {
    "type": "Identifier",
    "value": "AliasA",
    "start": 497,
    "end": 503
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 503,
    "end": 504
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 505,
    "end": 506
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 507,
    "end": 512
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 513,
    "end": 514
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 514,
    "end": 515
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 516,
    "end": 517
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 517,
    "end": 518
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 518,
    "end": 519
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 520,
    "end": 521
  },
  {
    "type": "Identifier",
    "value": "n",
    "start": 522,
    "end": 523
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 523,
    "end": 524
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 525,
    "end": 526
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 527,
    "end": 529
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 530,
    "end": 531
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 531,
    "end": 532
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 533,
    "end": 536
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 537,
    "end": 538
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 538,
    "end": 539
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 539,
    "end": 540
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 541,
    "end": 543
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 544,
    "end": 545
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 546,
    "end": 549
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 550,
    "end": 551
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 551,
    "end": 552
  },
  {
    "type": "Identifier",
    "value": "AliasA",
    "start": 552,
    "end": 558
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 558,
    "end": 559
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 560,
    "end": 561
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 562,
    "end": 567
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 568,
    "end": 569
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 569,
    "end": 570
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 571,
    "end": 572
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 572,
    "end": 573
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 573,
    "end": 574
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 575,
    "end": 576
  },
  {
    "type": "Identifier",
    "value": "s",
    "start": 577,
    "end": 578
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 578,
    "end": 579
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 580,
    "end": 581
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 582,
    "end": 587
  },
  {
    "type": "Identifier",
    "value": "n1",
    "start": 588,
    "end": 590
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 590,
    "end": 591
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 592,
    "end": 593
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 593,
    "end": 594
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 594,
    "end": 595
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 596,
    "end": 597
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 598,
    "end": 599
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 599,
    "end": 600
  },
  {
    "type": "Identifier",
    "value": "AliasA",
    "start": 600,
    "end": 606
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 606,
    "end": 607
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 608,
    "end": 613
  },
  {
    "type": "Identifier",
    "value": "n2",
    "start": 614,
    "end": 616
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 616,
    "end": 617
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 618,
    "end": 619
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 619,
    "end": 620
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 620,
    "end": 621
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 622,
    "end": 623
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 624,
    "end": 625
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 625,
    "end": 626
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 626,
    "end": 627
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 627,
    "end": 628
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 629,
    "end": 634
  },
  {
    "type": "Identifier",
    "value": "s1",
    "start": 635,
    "end": 637
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 637,
    "end": 638
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 639,
    "end": 640
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 640,
    "end": 641
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 641,
    "end": 642
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 643,
    "end": 644
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 645,
    "end": 646
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 646,
    "end": 647
  },
  {
    "type": "Identifier",
    "value": "AliasA",
    "start": 647,
    "end": 653
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 653,
    "end": 654
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 655,
    "end": 660
  },
  {
    "type": "Identifier",
    "value": "s2",
    "start": 661,
    "end": 663
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 663,
    "end": 664
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 665,
    "end": 666
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 666,
    "end": 667
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 667,
    "end": 668
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 669,
    "end": 670
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 671,
    "end": 672
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 672,
    "end": 673
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 673,
    "end": 674
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 674,
    "end": 675
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 676,
    "end": 681
  },
  {
    "type": "Identifier",
    "value": "n3",
    "start": 682,
    "end": 684
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 684,
    "end": 685
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 686,
    "end": 687
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 687,
    "end": 688
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 688,
    "end": 689
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 690,
    "end": 691
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 692,
    "end": 693
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 693,
    "end": 694
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 694,
    "end": 695
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 695,
    "end": 696
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 697,
    "end": 702
  },
  {
    "type": "Identifier",
    "value": "s3",
    "start": 703,
    "end": 705
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 705,
    "end": 706
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 707,
    "end": 708
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 708,
    "end": 709
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 709,
    "end": 710
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 711,
    "end": 712
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 713,
    "end": 714
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 714,
    "end": 715
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 715,
    "end": 716
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 716,
    "end": 717
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 718,
    "end": 727
  },
  {
    "type": "Identifier",
    "value": "L",
    "start": 728,
    "end": 729
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 730,
    "end": 731
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 732,
    "end": 738
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 739,
    "end": 743
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 744,
    "end": 745
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 746,
    "end": 747
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 748,
    "end": 749
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 750,
    "end": 751
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 752,
    "end": 753
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 753,
    "end": 754
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 755,
    "end": 756
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 757,
    "end": 758
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 759,
    "end": 760
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 761,
    "end": 762
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 763,
    "end": 764
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 765,
    "end": 774
  },
  {
    "type": "Identifier",
    "value": "R",
    "start": 775,
    "end": 776
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 777,
    "end": 778
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 779,
    "end": 785
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 786,
    "end": 790
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 791,
    "end": 792
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 793,
    "end": 794
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 795,
    "end": 796
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 797,
    "end": 798
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 799,
    "end": 800
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 800,
    "end": 801
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 802,
    "end": 803
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 804,
    "end": 805
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 806,
    "end": 807
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 807,
    "end": 808
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 809,
    "end": 810
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 811,
    "end": 812
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 813,
    "end": 814
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 815,
    "end": 816
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 817,
    "end": 818
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 819,
    "end": 828
  },
  {
    "type": "Identifier",
    "value": "W",
    "start": 829,
    "end": 830
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 831,
    "end": 832
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 833,
    "end": 839
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 840,
    "end": 844
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 845,
    "end": 846
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 847,
    "end": 848
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 849,
    "end": 850
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 851,
    "end": 852
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 853,
    "end": 854
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 854,
    "end": 855
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 856,
    "end": 857
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 858,
    "end": 859
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 860,
    "end": 861
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 862,
    "end": 863
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 864,
    "end": 865
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 866,
    "end": 873
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 874,
    "end": 879
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 880,
    "end": 881
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 881,
    "end": 882
  },
  {
    "type": "Identifier",
    "value": "L",
    "start": 883,
    "end": 884
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 884,
    "end": 885
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 885,
    "end": 886
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 886,
    "end": 887
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 887,
    "end": 888
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 888,
    "end": 889
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 890,
    "end": 897
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 898,
    "end": 903
  },
  {
    "type": "Identifier",
    "value": "r",
    "start": 904,
    "end": 905
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 905,
    "end": 906
  },
  {
    "type": "Identifier",
    "value": "R",
    "start": 907,
    "end": 908
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 908,
    "end": 909
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 909,
    "end": 910
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 910,
    "end": 911
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 911,
    "end": 912
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 912,
    "end": 913
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 914,
    "end": 921
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 922,
    "end": 927
  },
  {
    "type": "Identifier",
    "value": "w",
    "start": 928,
    "end": 929
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 929,
    "end": 930
  },
  {
    "type": "Identifier",
    "value": "W",
    "start": 931,
    "end": 932
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 932,
    "end": 933
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 933,
    "end": 934
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 934,
    "end": 935
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 935,
    "end": 936
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 936,
    "end": 937
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 938,
    "end": 940
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 941,
    "end": 942
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 942,
    "end": 943
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 944,
    "end": 947
  },
  {
    "type": "Identifier",
    "value": "r",
    "start": 948,
    "end": 949
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 949,
    "end": 950
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 951,
    "end": 952
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 953,
    "end": 958
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 959,
    "end": 960
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 961,
    "end": 962
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 963,
    "end": 964
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 964,
    "end": 965
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 966,
    "end": 967
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 968,
    "end": 970
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 971,
    "end": 972
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 972,
    "end": 973
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 974,
    "end": 977
  },
  {
    "type": "Identifier",
    "value": "w",
    "start": 978,
    "end": 979
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 979,
    "end": 980
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 981,
    "end": 982
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 983,
    "end": 988
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 989,
    "end": 990
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 991,
    "end": 992
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 993,
    "end": 994
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 994,
    "end": 995
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 996,
    "end": 997
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 998,
    "end": 1003
  },
  {
    "type": "Identifier",
    "value": "lr",
    "start": 1004,
    "end": 1006
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1006,
    "end": 1007
  },
  {
    "type": "Identifier",
    "value": "R",
    "start": 1008,
    "end": 1009
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1009,
    "end": 1010
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1010,
    "end": 1011
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1011,
    "end": 1012
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1012,
    "end": 1013
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1014,
    "end": 1015
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 1016,
    "end": 1017
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1017,
    "end": 1018
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1019,
    "end": 1024
  },
  {
    "type": "Identifier",
    "value": "rl",
    "start": 1025,
    "end": 1027
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1027,
    "end": 1028
  },
  {
    "type": "Identifier",
    "value": "L",
    "start": 1029,
    "end": 1030
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1030,
    "end": 1031
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1031,
    "end": 1032
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1032,
    "end": 1033
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1033,
    "end": 1034
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1035,
    "end": 1036
  },
  {
    "type": "Identifier",
    "value": "r",
    "start": 1037,
    "end": 1038
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1038,
    "end": 1039
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1040,
    "end": 1045
  },
  {
    "type": "Identifier",
    "value": "lw",
    "start": 1046,
    "end": 1048
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1048,
    "end": 1049
  },
  {
    "type": "Identifier",
    "value": "W",
    "start": 1050,
    "end": 1051
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1051,
    "end": 1052
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1052,
    "end": 1053
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1053,
    "end": 1054
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1054,
    "end": 1055
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1056,
    "end": 1057
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 1058,
    "end": 1059
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1059,
    "end": 1060
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1061,
    "end": 1068
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 1069,
    "end": 1073
  },
  {
    "type": "Identifier",
    "value": "Ambient",
    "start": 1074,
    "end": 1081
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1082,
    "end": 1083
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1084,
    "end": 1085
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1085,
    "end": 1086
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1087,
    "end": 1088
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1089,
    "end": 1090
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 1091,
    "end": 1095
  },
  {
    "type": "Identifier",
    "value": "Computed",
    "start": 1096,
    "end": 1104
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1105,
    "end": 1106
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1107,
    "end": 1108
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1109,
    "end": 1110
  },
  {
    "type": "Identifier",
    "value": "Math",
    "start": 1111,
    "end": 1115
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1115,
    "end": 1116
  },
  {
    "type": "Identifier",
    "value": "random",
    "start": 1116,
    "end": 1122
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1122,
    "end": 1123
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1123,
    "end": 1124
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1124,
    "end": 1125
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1126,
    "end": 1127
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1128,
    "end": 1129
  },
  {
    "type": "Identifier",
    "value": "Math",
    "start": 1130,
    "end": 1134
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1134,
    "end": 1135
  },
  {
    "type": "Identifier",
    "value": "random",
    "start": 1135,
    "end": 1141
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1141,
    "end": 1142
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1142,
    "end": 1143
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1144,
    "end": 1145
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1146,
    "end": 1153
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1154,
    "end": 1159
  },
  {
    "type": "Identifier",
    "value": "ambient",
    "start": 1160,
    "end": 1167
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1167,
    "end": 1168
  },
  {
    "type": "Identifier",
    "value": "Ambient",
    "start": 1169,
    "end": 1176
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1176,
    "end": 1177
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1178,
    "end": 1185
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1186,
    "end": 1191
  },
  {
    "type": "Identifier",
    "value": "computed",
    "start": 1192,
    "end": 1200
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1200,
    "end": 1201
  },
  {
    "type": "Identifier",
    "value": "Computed",
    "start": 1202,
    "end": 1210
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1210,
    "end": 1211
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1212,
    "end": 1214
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1215,
    "end": 1216
  },
  {
    "type": "Identifier",
    "value": "ambient",
    "start": 1216,
    "end": 1223
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 1224,
    "end": 1227
  },
  {
    "type": "Identifier",
    "value": "computed",
    "start": 1228,
    "end": 1236
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1236,
    "end": 1237
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1238,
    "end": 1239
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1240,
    "end": 1245
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1246,
    "end": 1247
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1248,
    "end": 1249
  },
  {
    "type": "Identifier",
    "value": "ambient",
    "start": 1250,
    "end": 1257
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1257,
    "end": 1258
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1259,
    "end": 1260
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1261,
    "end": 1263
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1264,
    "end": 1265
  },
  {
    "type": "Identifier",
    "value": "computed",
    "start": 1265,
    "end": 1273
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 1274,
    "end": 1277
  },
  {
    "type": "Identifier",
    "value": "Computed",
    "start": 1278,
    "end": 1286
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1286,
    "end": 1287
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1287,
    "end": 1288
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1288,
    "end": 1289
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1290,
    "end": 1291
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1292,
    "end": 1297
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1298,
    "end": 1299
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1299,
    "end": 1300
  },
  {
    "type": "Identifier",
    "value": "Computed",
    "start": 1301,
    "end": 1309
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1309,
    "end": 1310
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1310,
    "end": 1311
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1312,
    "end": 1313
  },
  {
    "type": "Identifier",
    "value": "computed",
    "start": 1314,
    "end": 1322
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1322,
    "end": 1323
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1324,
    "end": 1325
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1326,
    "end": 1330
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1331,
    "end": 1332
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1333,
    "end": 1334
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 1335,
    "end": 1336
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1336,
    "end": 1337
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1337,
    "end": 1338
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1339,
    "end": 1346
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 1347,
    "end": 1348
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1348,
    "end": 1349
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1349,
    "end": 1350
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1351,
    "end": 1352
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1353,
    "end": 1357
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1358,
    "end": 1359
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1360,
    "end": 1365
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1365,
    "end": 1366
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1367,
    "end": 1371
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1372,
    "end": 1373
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1374,
    "end": 1375
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 1376,
    "end": 1377
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1377,
    "end": 1378
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1378,
    "end": 1379
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1380,
    "end": 1387
  },
  {
    "type": "Identifier",
    "value": "N",
    "start": 1388,
    "end": 1389
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1389,
    "end": 1390
  },
  {
    "type": "Identifier",
    "value": "AliasA",
    "start": 1390,
    "end": 1396
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1397,
    "end": 1398
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1399,
    "end": 1403
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1404,
    "end": 1405
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1406,
    "end": 1411
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1411,
    "end": 1412
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1413,
    "end": 1417
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 1418,
    "end": 1419
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1420,
    "end": 1421
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 1422,
    "end": 1423
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1423,
    "end": 1424
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1424,
    "end": 1425
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1426,
    "end": 1433
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 1434,
    "end": 1435
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1435,
    "end": 1436
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1436,
    "end": 1437
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1438,
    "end": 1439
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1440,
    "end": 1444
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1445,
    "end": 1446
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1447,
    "end": 1452
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1452,
    "end": 1453
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1454,
    "end": 1459
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1460,
    "end": 1461
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1461,
    "end": 1462
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1463,
    "end": 1464
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1465,
    "end": 1466
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1467,
    "end": 1472
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1472,
    "end": 1473
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1474,
    "end": 1479
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1480,
    "end": 1481
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1481,
    "end": 1482
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1483,
    "end": 1484
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1485,
    "end": 1486
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1487,
    "end": 1491
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1491,
    "end": 1492
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1493,
    "end": 1498
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1499,
    "end": 1500
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1500,
    "end": 1501
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 1502,
    "end": 1503
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1504,
    "end": 1505
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1506,
    "end": 1511
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1511,
    "end": 1512
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 1513,
    "end": 1517
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1518,
    "end": 1522
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1523,
    "end": 1524
  },
  {
    "type": "Identifier",
    "value": "NaNValue",
    "start": 1525,
    "end": 1533
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1534,
    "end": 1535
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1536,
    "end": 1537
  },
  {
    "type": "Punctuator",
    "value": "/",
    "start": 1538,
    "end": 1539
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1540,
    "end": 1541
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1541,
    "end": 1542
  },
  {
    "type": "Identifier",
    "value": "InfinityValue",
    "start": 1543,
    "end": 1556
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1557,
    "end": 1558
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1559,
    "end": 1560
  },
  {
    "type": "Punctuator",
    "value": "/",
    "start": 1561,
    "end": 1562
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1563,
    "end": 1564
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1564,
    "end": 1565
  },
  {
    "type": "Identifier",
    "value": "Zero",
    "start": 1566,
    "end": 1570
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1571,
    "end": 1572
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1573,
    "end": 1574
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1574,
    "end": 1575
  },
  {
    "type": "Identifier",
    "value": "MinusZero",
    "start": 1576,
    "end": 1585
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1586,
    "end": 1587
  },
  {
    "type": "Punctuator",
    "value": "-",
    "start": 1588,
    "end": 1589
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1589,
    "end": 1590
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1591,
    "end": 1592
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1593,
    "end": 1600
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1601,
    "end": 1606
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1607,
    "end": 1611
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1611,
    "end": 1612
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1613,
    "end": 1617
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1617,
    "end": 1618
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1619,
    "end": 1626
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1627,
    "end": 1632
  },
  {
    "type": "Identifier",
    "value": "nan",
    "start": 1633,
    "end": 1636
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1636,
    "end": 1637
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1638,
    "end": 1642
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1642,
    "end": 1643
  },
  {
    "type": "Identifier",
    "value": "NaNValue",
    "start": 1643,
    "end": 1651
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1651,
    "end": 1652
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1653,
    "end": 1655
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1656,
    "end": 1657
  },
  {
    "type": "Identifier",
    "value": "nan",
    "start": 1657,
    "end": 1660
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 1661,
    "end": 1664
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1665,
    "end": 1669
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1669,
    "end": 1670
  },
  {
    "type": "Identifier",
    "value": "NaNValue",
    "start": 1670,
    "end": 1678
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1678,
    "end": 1679
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1680,
    "end": 1681
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1682,
    "end": 1687
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1688,
    "end": 1689
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1689,
    "end": 1690
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1691,
    "end": 1695
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1695,
    "end": 1696
  },
  {
    "type": "Identifier",
    "value": "NaNValue",
    "start": 1696,
    "end": 1704
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1705,
    "end": 1706
  },
  {
    "type": "Identifier",
    "value": "nan",
    "start": 1707,
    "end": 1710
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1710,
    "end": 1711
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1712,
    "end": 1713
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1714,
    "end": 1716
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1717,
    "end": 1718
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1718,
    "end": 1722
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 1723,
    "end": 1726
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1727,
    "end": 1731
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1731,
    "end": 1732
  },
  {
    "type": "Identifier",
    "value": "NaNValue",
    "start": 1732,
    "end": 1740
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1740,
    "end": 1741
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1742,
    "end": 1743
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1744,
    "end": 1749
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1750,
    "end": 1751
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1751,
    "end": 1752
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1753,
    "end": 1757
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1757,
    "end": 1758
  },
  {
    "type": "Identifier",
    "value": "NaNValue",
    "start": 1758,
    "end": 1766
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1767,
    "end": 1768
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1769,
    "end": 1773
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1773,
    "end": 1774
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1775,
    "end": 1776
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1777,
    "end": 1779
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1780,
    "end": 1781
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1781,
    "end": 1785
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 1786,
    "end": 1789
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1790,
    "end": 1794
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1794,
    "end": 1795
  },
  {
    "type": "Identifier",
    "value": "InfinityValue",
    "start": 1795,
    "end": 1808
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1808,
    "end": 1809
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1810,
    "end": 1811
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1812,
    "end": 1817
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1818,
    "end": 1819
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1819,
    "end": 1820
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1821,
    "end": 1825
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1825,
    "end": 1826
  },
  {
    "type": "Identifier",
    "value": "InfinityValue",
    "start": 1826,
    "end": 1839
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1840,
    "end": 1841
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1842,
    "end": 1846
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1846,
    "end": 1847
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1848,
    "end": 1849
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1850,
    "end": 1852
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1853,
    "end": 1854
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1854,
    "end": 1858
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 1859,
    "end": 1862
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1863,
    "end": 1867
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1867,
    "end": 1868
  },
  {
    "type": "Identifier",
    "value": "Zero",
    "start": 1868,
    "end": 1872
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1873,
    "end": 1875
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1876,
    "end": 1880
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 1881,
    "end": 1884
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1885,
    "end": 1889
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1889,
    "end": 1890
  },
  {
    "type": "Identifier",
    "value": "MinusZero",
    "start": 1890,
    "end": 1899
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1899,
    "end": 1900
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1901,
    "end": 1902
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1903,
    "end": 1908
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1909,
    "end": 1910
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1910,
    "end": 1911
  },
  {
    "type": "Identifier",
    "value": "Edge",
    "start": 1912,
    "end": 1916
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1916,
    "end": 1917
  },
  {
    "type": "Identifier",
    "value": "Zero",
    "start": 1917,
    "end": 1921
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1922,
    "end": 1923
  },
  {
    "type": "Identifier",
    "value": "edge",
    "start": 1924,
    "end": 1928
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1928,
    "end": 1929
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1930,
    "end": 1931
  }
]
```
