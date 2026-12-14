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
        "name": "append",
        "optional": false,
        "typeAnnotation": null,
        "start": 17,
        "end": 23
      },
      "generator": false,
      "async": false,
      "declare": true,
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 24,
              "end": 25
            },
            "constraint": {
              "type": "TSTypeOperator",
              "operator": "readonly",
              "typeAnnotation": {
                "type": "TSArrayType",
                "elementType": {
                  "type": "TSUnknownKeyword",
                  "start": 43,
                  "end": 50
                },
                "start": 43,
                "end": 52
              },
              "start": 34,
              "end": 52
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 24,
            "end": 52
          }
        ],
        "start": 23,
        "end": 53
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "tail",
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
                "start": 60,
                "end": 61
              },
              "typeArguments": null,
              "start": 60,
              "end": 61
            },
            "start": 58,
            "end": 61
          },
          "start": 54,
          "end": 61
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSTupleType",
          "elementTypes": [
            {
              "type": "TSNamedTupleMember",
              "label": {
                "type": "Identifier",
                "decorators": [],
                "name": "prefix",
                "optional": false,
                "typeAnnotation": null,
                "start": 65,
                "end": 71
              },
              "elementType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 0,
                  "raw": "0",
                  "start": 74,
                  "end": 75
                },
                "start": 74,
                "end": 75
              },
              "optional": true,
              "start": 65,
              "end": 75
            },
            {
              "type": "TSRestType",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 80,
                  "end": 81
                },
                "typeArguments": null,
                "start": 80,
                "end": 81
              },
              "start": 77,
              "end": 81
            }
          ],
          "start": 64,
          "end": 82
        },
        "start": 62,
        "end": 82
      },
      "body": null,
      "expression": false,
      "start": 0,
      "end": 83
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
            "name": "required",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSNamedTupleMember",
                    "label": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "middle",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 109,
                      "end": 115
                    },
                    "elementType": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 1,
                        "raw": "1",
                        "start": 117,
                        "end": 118
                      },
                      "start": 117,
                      "end": 118
                    },
                    "optional": false,
                    "start": 109,
                    "end": 118
                  },
                  {
                    "type": "TSNamedTupleMember",
                    "label": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "last",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 120,
                      "end": 124
                    },
                    "elementType": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 2,
                        "raw": "2",
                        "start": 126,
                        "end": 127
                      },
                      "start": 126,
                      "end": 127
                    },
                    "optional": false,
                    "start": 120,
                    "end": 127
                  }
                ],
                "start": 108,
                "end": 128
              },
              "start": 106,
              "end": 128
            },
            "start": 98,
            "end": 128
          },
          "init": null,
          "definite": false,
          "start": 98,
          "end": 128
        }
      ],
      "declare": true,
      "start": 84,
      "end": 129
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
            "name": "optional",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSNamedTupleMember",
                    "label": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "middle",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 155,
                      "end": 161
                    },
                    "elementType": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 1,
                        "raw": "1",
                        "start": 163,
                        "end": 164
                      },
                      "start": 163,
                      "end": 164
                    },
                    "optional": false,
                    "start": 155,
                    "end": 164
                  },
                  {
                    "type": "TSNamedTupleMember",
                    "label": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "last",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 166,
                      "end": 170
                    },
                    "elementType": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 2,
                        "raw": "2",
                        "start": 173,
                        "end": 174
                      },
                      "start": 173,
                      "end": 174
                    },
                    "optional": true,
                    "start": 166,
                    "end": 174
                  }
                ],
                "start": 154,
                "end": 175
              },
              "start": 152,
              "end": 175
            },
            "start": 144,
            "end": 175
          },
          "init": null,
          "definite": false,
          "start": 144,
          "end": 175
        }
      ],
      "declare": true,
      "start": 130,
      "end": 176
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
            "name": "withRequired",
            "optional": false,
            "typeAnnotation": null,
            "start": 184,
            "end": 196
          },
          "init": {
            "type": "CallExpression",
            "callee": {
              "type": "Identifier",
              "decorators": [],
              "name": "append",
              "optional": false,
              "typeAnnotation": null,
              "start": 199,
              "end": 205
            },
            "typeArguments": null,
            "arguments": [
              {
                "type": "Identifier",
                "decorators": [],
                "name": "required",
                "optional": false,
                "typeAnnotation": null,
                "start": 206,
                "end": 214
              }
            ],
            "optional": false,
            "start": 199,
            "end": 215
          },
          "definite": false,
          "start": 184,
          "end": 215
        }
      ],
      "declare": false,
      "start": 178,
      "end": 216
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
            "name": "withOptional",
            "optional": false,
            "typeAnnotation": null,
            "start": 223,
            "end": 235
          },
          "init": {
            "type": "CallExpression",
            "callee": {
              "type": "Identifier",
              "decorators": [],
              "name": "append",
              "optional": false,
              "typeAnnotation": null,
              "start": 238,
              "end": 244
            },
            "typeArguments": null,
            "arguments": [
              {
                "type": "Identifier",
                "decorators": [],
                "name": "optional",
                "optional": false,
                "typeAnnotation": null,
                "start": 245,
                "end": 253
              }
            ],
            "optional": false,
            "start": 238,
            "end": 254
          },
          "definite": false,
          "start": 223,
          "end": 254
        }
      ],
      "declare": false,
      "start": 217,
      "end": 255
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
            "name": "withEmpty",
            "optional": false,
            "typeAnnotation": null,
            "start": 262,
            "end": 271
          },
          "init": {
            "type": "CallExpression",
            "callee": {
              "type": "Identifier",
              "decorators": [],
              "name": "append",
              "optional": false,
              "typeAnnotation": null,
              "start": 274,
              "end": 280
            },
            "typeArguments": null,
            "arguments": [
              {
                "type": "TSAsExpression",
                "expression": {
                  "type": "ArrayExpression",
                  "elements": [],
                  "start": 281,
                  "end": 283
                },
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "const",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 287,
                    "end": 292
                  },
                  "typeArguments": null,
                  "start": 287,
                  "end": 292
                },
                "start": 281,
                "end": 292
              }
            ],
            "optional": false,
            "start": 274,
            "end": 293
          },
          "definite": false,
          "start": 262,
          "end": 293
        }
      ],
      "declare": false,
      "start": 256,
      "end": 294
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
            "name": "acceptRequired",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 0,
                          "raw": "0",
                          "start": 319,
                          "end": 320
                        },
                        "start": 319,
                        "end": 320
                      },
                      {
                        "type": "TSUndefinedKeyword",
                        "start": 323,
                        "end": 332
                      }
                    ],
                    "start": 319,
                    "end": 332
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": 1,
                      "raw": "1",
                      "start": 334,
                      "end": 335
                    },
                    "start": 334,
                    "end": 335
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": 2,
                      "raw": "2",
                      "start": 337,
                      "end": 338
                    },
                    "start": 337,
                    "end": 338
                  }
                ],
                "start": 318,
                "end": 339
              },
              "start": 316,
              "end": 339
            },
            "start": 302,
            "end": 339
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "withRequired",
            "optional": false,
            "typeAnnotation": null,
            "start": 342,
            "end": 354
          },
          "definite": false,
          "start": 302,
          "end": 354
        }
      ],
      "declare": false,
      "start": 296,
      "end": 355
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
            "name": "acceptOptional",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 0,
                          "raw": "0",
                          "start": 379,
                          "end": 380
                        },
                        "start": 379,
                        "end": 380
                      },
                      {
                        "type": "TSUndefinedKeyword",
                        "start": 383,
                        "end": 392
                      }
                    ],
                    "start": 379,
                    "end": 392
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": 1,
                      "raw": "1",
                      "start": 394,
                      "end": 395
                    },
                    "start": 394,
                    "end": 395
                  },
                  {
                    "type": "TSOptionalType",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 2,
                        "raw": "2",
                        "start": 397,
                        "end": 398
                      },
                      "start": 397,
                      "end": 398
                    },
                    "start": 397,
                    "end": 399
                  }
                ],
                "start": 378,
                "end": 400
              },
              "start": 376,
              "end": 400
            },
            "start": 362,
            "end": 400
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "withOptional",
            "optional": false,
            "typeAnnotation": null,
            "start": 403,
            "end": 415
          },
          "definite": false,
          "start": 362,
          "end": 415
        }
      ],
      "declare": false,
      "start": 356,
      "end": 416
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
            "name": "acceptEmpty",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSOptionalType",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 0,
                        "raw": "0",
                        "start": 437,
                        "end": 438
                      },
                      "start": 437,
                      "end": 438
                    },
                    "start": 437,
                    "end": 439
                  }
                ],
                "start": 436,
                "end": 440
              },
              "start": 434,
              "end": 440
            },
            "start": 423,
            "end": 440
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "withEmpty",
            "optional": false,
            "typeAnnotation": null,
            "start": 443,
            "end": 452
          },
          "definite": false,
          "start": 423,
          "end": 452
        }
      ],
      "declare": false,
      "start": 417,
      "end": 453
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
            "name": "showRequired",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNeverKeyword",
                "start": 474,
                "end": 479
              },
              "start": 472,
              "end": 479
            },
            "start": 460,
            "end": 479
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "withRequired",
            "optional": false,
            "typeAnnotation": null,
            "start": 482,
            "end": 494
          },
          "definite": false,
          "start": 460,
          "end": 494
        }
      ],
      "declare": false,
      "start": 454,
      "end": 495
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
            "name": "showOptional",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNeverKeyword",
                "start": 516,
                "end": 521
              },
              "start": 514,
              "end": 521
            },
            "start": 502,
            "end": 521
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "withOptional",
            "optional": false,
            "typeAnnotation": null,
            "start": 524,
            "end": 536
          },
          "definite": false,
          "start": 502,
          "end": 536
        }
      ],
      "declare": false,
      "start": 496,
      "end": 537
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
            "name": "showEmpty",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNeverKeyword",
                "start": 555,
                "end": 560
              },
              "start": 553,
              "end": 560
            },
            "start": 544,
            "end": 560
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "withEmpty",
            "optional": false,
            "typeAnnotation": null,
            "start": 563,
            "end": 572
          },
          "definite": false,
          "start": 544,
          "end": 572
        }
      ],
      "declare": false,
      "start": 538,
      "end": 573
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 573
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
    "value": "append",
    "start": 17,
    "end": 23
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 23,
    "end": 24
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 24,
    "end": 25
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 26,
    "end": 33
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 34,
    "end": 42
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 43,
    "end": 50
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 50,
    "end": 51
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 51,
    "end": 52
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 52,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 53,
    "end": 54
  },
  {
    "type": "Identifier",
    "value": "tail",
    "start": 54,
    "end": 58
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 58,
    "end": 59
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 60,
    "end": 61
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 61,
    "end": 62
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 62,
    "end": 63
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 64,
    "end": 65
  },
  {
    "type": "Identifier",
    "value": "prefix",
    "start": 65,
    "end": 71
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 71,
    "end": 72
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 72,
    "end": 73
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 74,
    "end": 75
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 75,
    "end": 76
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 77,
    "end": 80
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 80,
    "end": 81
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 81,
    "end": 82
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 82,
    "end": 83
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 84,
    "end": 91
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 92,
    "end": 97
  },
  {
    "type": "Identifier",
    "value": "required",
    "start": 98,
    "end": 106
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 106,
    "end": 107
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 108,
    "end": 109
  },
  {
    "type": "Identifier",
    "value": "middle",
    "start": 109,
    "end": 115
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 115,
    "end": 116
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 117,
    "end": 118
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 118,
    "end": 119
  },
  {
    "type": "Identifier",
    "value": "last",
    "start": 120,
    "end": 124
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 124,
    "end": 125
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 126,
    "end": 127
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 127,
    "end": 128
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 128,
    "end": 129
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 130,
    "end": 137
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 138,
    "end": 143
  },
  {
    "type": "Identifier",
    "value": "optional",
    "start": 144,
    "end": 152
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 152,
    "end": 153
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 154,
    "end": 155
  },
  {
    "type": "Identifier",
    "value": "middle",
    "start": 155,
    "end": 161
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 161,
    "end": 162
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 163,
    "end": 164
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 164,
    "end": 165
  },
  {
    "type": "Identifier",
    "value": "last",
    "start": 166,
    "end": 170
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 170,
    "end": 171
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 171,
    "end": 172
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 173,
    "end": 174
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 174,
    "end": 175
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 175,
    "end": 176
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 178,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "withRequired",
    "start": 184,
    "end": 196
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 197,
    "end": 198
  },
  {
    "type": "Identifier",
    "value": "append",
    "start": 199,
    "end": 205
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 205,
    "end": 206
  },
  {
    "type": "Identifier",
    "value": "required",
    "start": 206,
    "end": 214
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 214,
    "end": 215
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 215,
    "end": 216
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 217,
    "end": 222
  },
  {
    "type": "Identifier",
    "value": "withOptional",
    "start": 223,
    "end": 235
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 236,
    "end": 237
  },
  {
    "type": "Identifier",
    "value": "append",
    "start": 238,
    "end": 244
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 244,
    "end": 245
  },
  {
    "type": "Identifier",
    "value": "optional",
    "start": 245,
    "end": 253
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 253,
    "end": 254
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 254,
    "end": 255
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 256,
    "end": 261
  },
  {
    "type": "Identifier",
    "value": "withEmpty",
    "start": 262,
    "end": 271
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 272,
    "end": 273
  },
  {
    "type": "Identifier",
    "value": "append",
    "start": 274,
    "end": 280
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 280,
    "end": 281
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 281,
    "end": 282
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 282,
    "end": 283
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 284,
    "end": 286
  },
  {
    "type": "Identifier",
    "value": "const",
    "start": 287,
    "end": 292
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 292,
    "end": 293
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 293,
    "end": 294
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 296,
    "end": 301
  },
  {
    "type": "Identifier",
    "value": "acceptRequired",
    "start": 302,
    "end": 316
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 316,
    "end": 317
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 318,
    "end": 319
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 319,
    "end": 320
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 321,
    "end": 322
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 323,
    "end": 332
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 332,
    "end": 333
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 334,
    "end": 335
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 335,
    "end": 336
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 337,
    "end": 338
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 338,
    "end": 339
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 340,
    "end": 341
  },
  {
    "type": "Identifier",
    "value": "withRequired",
    "start": 342,
    "end": 354
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 354,
    "end": 355
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 356,
    "end": 361
  },
  {
    "type": "Identifier",
    "value": "acceptOptional",
    "start": 362,
    "end": 376
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 376,
    "end": 377
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 378,
    "end": 379
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 379,
    "end": 380
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 381,
    "end": 382
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 383,
    "end": 392
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 392,
    "end": 393
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 394,
    "end": 395
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 395,
    "end": 396
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 397,
    "end": 398
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 398,
    "end": 399
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 399,
    "end": 400
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 401,
    "end": 402
  },
  {
    "type": "Identifier",
    "value": "withOptional",
    "start": 403,
    "end": 415
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 415,
    "end": 416
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 417,
    "end": 422
  },
  {
    "type": "Identifier",
    "value": "acceptEmpty",
    "start": 423,
    "end": 434
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 434,
    "end": 435
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 436,
    "end": 437
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 437,
    "end": 438
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 438,
    "end": 439
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 439,
    "end": 440
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 441,
    "end": 442
  },
  {
    "type": "Identifier",
    "value": "withEmpty",
    "start": 443,
    "end": 452
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 452,
    "end": 453
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 454,
    "end": 459
  },
  {
    "type": "Identifier",
    "value": "showRequired",
    "start": 460,
    "end": 472
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 472,
    "end": 473
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 474,
    "end": 479
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 480,
    "end": 481
  },
  {
    "type": "Identifier",
    "value": "withRequired",
    "start": 482,
    "end": 494
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 494,
    "end": 495
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 496,
    "end": 501
  },
  {
    "type": "Identifier",
    "value": "showOptional",
    "start": 502,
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
    "value": "never",
    "start": 516,
    "end": 521
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 522,
    "end": 523
  },
  {
    "type": "Identifier",
    "value": "withOptional",
    "start": 524,
    "end": 536
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 536,
    "end": 537
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 538,
    "end": 543
  },
  {
    "type": "Identifier",
    "value": "showEmpty",
    "start": 544,
    "end": 553
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 553,
    "end": 554
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 555,
    "end": 560
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 561,
    "end": 562
  },
  {
    "type": "Identifier",
    "value": "withEmpty",
    "start": 563,
    "end": 572
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 572,
    "end": 573
  }
]
```
