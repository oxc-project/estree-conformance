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
        "name": "NumE",
        "optional": false,
        "typeAnnotation": null,
        "start": 5,
        "end": 9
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
              "start": 12,
              "end": 13
            },
            "initializer": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 16,
              "end": 17
            },
            "computed": false,
            "start": 12,
            "end": 17
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 19,
              "end": 20
            },
            "initializer": {
              "type": "Literal",
              "value": 2,
              "raw": "2",
              "start": 23,
              "end": 24
            },
            "computed": false,
            "start": 19,
            "end": 24
          }
        ],
        "start": 10,
        "end": 26
      },
      "const": false,
      "declare": false,
      "start": 0,
      "end": 26
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "StrE",
        "optional": false,
        "typeAnnotation": null,
        "start": 32,
        "end": 36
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
              "start": 39,
              "end": 40
            },
            "initializer": {
              "type": "Literal",
              "value": "a",
              "raw": "'a'",
              "start": 43,
              "end": 46
            },
            "computed": false,
            "start": 39,
            "end": 46
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 48,
              "end": 49
            },
            "initializer": {
              "type": "Literal",
              "value": "b",
              "raw": "'b'",
              "start": 52,
              "end": 55
            },
            "computed": false,
            "start": 48,
            "end": 55
          }
        ],
        "start": 37,
        "end": 57
      },
      "const": false,
      "declare": false,
      "start": 27,
      "end": 57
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
            "name": "sym1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeOperator",
                "operator": "unique",
                "typeAnnotation": {
                  "type": "TSSymbolKeyword",
                  "start": 85,
                  "end": 91
                },
                "start": 78,
                "end": 91
              },
              "start": 76,
              "end": 91
            },
            "start": 72,
            "end": 91
          },
          "init": null,
          "definite": false,
          "start": 72,
          "end": 91
        }
      ],
      "declare": true,
      "start": 58,
      "end": 92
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
            "name": "sym2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeOperator",
                "operator": "unique",
                "typeAnnotation": {
                  "type": "TSSymbolKeyword",
                  "start": 120,
                  "end": 126
                },
                "start": 113,
                "end": 126
              },
              "start": 111,
              "end": 126
            },
            "start": 107,
            "end": 126
          },
          "init": null,
          "definite": false,
          "start": 107,
          "end": 126
        }
      ],
      "declare": true,
      "start": 93,
      "end": 127
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U1",
        "optional": false,
        "typeAnnotation": null,
        "start": 134,
        "end": 136
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSUnionType",
        "types": [
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 145,
                  "end": 149
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": 1,
                      "raw": "1",
                      "start": 151,
                      "end": 152
                    },
                    "start": 151,
                    "end": 152
                  },
                  "start": 149,
                  "end": 152
                },
                "accessibility": null,
                "static": false,
                "start": 145,
                "end": 153
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 154,
                  "end": 155
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 157,
                    "end": 163
                  },
                  "start": 155,
                  "end": 163
                },
                "accessibility": null,
                "static": false,
                "start": 154,
                "end": 163
              }
            ],
            "start": 143,
            "end": 165
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 172,
                  "end": 176
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": 2,
                      "raw": "2",
                      "start": 178,
                      "end": 179
                    },
                    "start": 178,
                    "end": 179
                  },
                  "start": 176,
                  "end": 179
                },
                "accessibility": null,
                "static": false,
                "start": 172,
                "end": 180
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "b",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 181,
                  "end": 182
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 184,
                    "end": 190
                  },
                  "start": 182,
                  "end": 190
                },
                "accessibility": null,
                "static": false,
                "start": 181,
                "end": 190
              }
            ],
            "start": 170,
            "end": 192
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 199,
                  "end": 203
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "TSQualifiedName",
                      "left": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "NumE",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 205,
                        "end": 209
                      },
                      "right": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "A",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 210,
                        "end": 211
                      },
                      "start": 205,
                      "end": 211
                    },
                    "typeArguments": null,
                    "start": 205,
                    "end": 211
                  },
                  "start": 203,
                  "end": 211
                },
                "accessibility": null,
                "static": false,
                "start": 199,
                "end": 212
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "c",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 213,
                  "end": 214
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 216,
                    "end": 222
                  },
                  "start": 214,
                  "end": 222
                },
                "accessibility": null,
                "static": false,
                "start": 213,
                "end": 222
              }
            ],
            "start": 197,
            "end": 224
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 231,
                  "end": 235
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "a",
                      "raw": "'a'",
                      "start": 237,
                      "end": 240
                    },
                    "start": 237,
                    "end": 240
                  },
                  "start": 235,
                  "end": 240
                },
                "accessibility": null,
                "static": false,
                "start": 231,
                "end": 241
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "d",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 242,
                  "end": 243
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 245,
                    "end": 251
                  },
                  "start": 243,
                  "end": 251
                },
                "accessibility": null,
                "static": false,
                "start": 242,
                "end": 251
              }
            ],
            "start": 229,
            "end": 253
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 260,
                  "end": 264
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "TSQualifiedName",
                      "left": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "StrE",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 266,
                        "end": 270
                      },
                      "right": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "B",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 271,
                        "end": 272
                      },
                      "start": 266,
                      "end": 272
                    },
                    "typeArguments": null,
                    "start": 266,
                    "end": 272
                  },
                  "start": 264,
                  "end": 272
                },
                "accessibility": null,
                "static": false,
                "start": 260,
                "end": 273
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "e",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 274,
                  "end": 275
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 277,
                    "end": 283
                  },
                  "start": 275,
                  "end": 283
                },
                "accessibility": null,
                "static": false,
                "start": 274,
                "end": 283
              }
            ],
            "start": 258,
            "end": 285
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 292,
                  "end": 296
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSTypeQuery",
                    "exprName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "sym1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 305,
                      "end": 309
                    },
                    "typeArguments": null,
                    "start": 298,
                    "end": 309
                  },
                  "start": 296,
                  "end": 309
                },
                "accessibility": null,
                "static": false,
                "start": 292,
                "end": 310
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "f",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 311,
                  "end": 312
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 314,
                    "end": 320
                  },
                  "start": 312,
                  "end": 320
                },
                "accessibility": null,
                "static": false,
                "start": 311,
                "end": 320
              }
            ],
            "start": 290,
            "end": 322
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 329,
                  "end": 333
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": true,
                      "raw": "true",
                      "start": 335,
                      "end": 339
                    },
                    "start": 335,
                    "end": 339
                  },
                  "start": 333,
                  "end": 339
                },
                "accessibility": null,
                "static": false,
                "start": 329,
                "end": 340
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "g",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 341,
                  "end": 342
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 344,
                    "end": 350
                  },
                  "start": 342,
                  "end": 350
                },
                "accessibility": null,
                "static": false,
                "start": 341,
                "end": 350
              }
            ],
            "start": 327,
            "end": 352
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 359,
                  "end": 363
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSNullKeyword",
                    "start": 365,
                    "end": 369
                  },
                  "start": 363,
                  "end": 369
                },
                "accessibility": null,
                "static": false,
                "start": 359,
                "end": 370
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "h",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 371,
                  "end": 372
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 374,
                    "end": 380
                  },
                  "start": 372,
                  "end": 380
                },
                "accessibility": null,
                "static": false,
                "start": 371,
                "end": 380
              }
            ],
            "start": 357,
            "end": 382
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 389,
                  "end": 393
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSUndefinedKeyword",
                    "start": 395,
                    "end": 404
                  },
                  "start": 393,
                  "end": 404
                },
                "accessibility": null,
                "static": false,
                "start": 389,
                "end": 405
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "i",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 406,
                  "end": 407
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 409,
                    "end": 415
                  },
                  "start": 407,
                  "end": 415
                },
                "accessibility": null,
                "static": false,
                "start": 406,
                "end": 415
              }
            ],
            "start": 387,
            "end": 417
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 424,
                  "end": 428
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSNeverKeyword",
                    "start": 430,
                    "end": 435
                  },
                  "start": 428,
                  "end": 435
                },
                "accessibility": null,
                "static": false,
                "start": 424,
                "end": 436
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "j",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 437,
                  "end": 438
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 440,
                    "end": 446
                  },
                  "start": 438,
                  "end": 446
                },
                "accessibility": null,
                "static": false,
                "start": 437,
                "end": 446
              }
            ],
            "start": 422,
            "end": 448
          },
          {
            "type": "TSTypeLiteral",
            "members": [
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": true,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 455,
                  "end": 459
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "opt",
                      "raw": "'opt'",
                      "start": 462,
                      "end": 467
                    },
                    "start": 462,
                    "end": 467
                  },
                  "start": 460,
                  "end": 467
                },
                "accessibility": null,
                "static": false,
                "start": 455,
                "end": 468
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "k",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 469,
                  "end": 470
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSStringKeyword",
                    "start": 472,
                    "end": 478
                  },
                  "start": 470,
                  "end": 478
                },
                "accessibility": null,
                "static": false,
                "start": 469,
                "end": 478
              }
            ],
            "start": 453,
            "end": 480
          },
          {
            "type": "TSIntersectionType",
            "types": [
              {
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
                      "name": "kind",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 488,
                      "end": 492
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "'x'",
                          "start": 494,
                          "end": 497
                        },
                        "start": 494,
                        "end": 497
                      },
                      "start": 492,
                      "end": 497
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 488,
                    "end": 497
                  }
                ],
                "start": 486,
                "end": 499
              },
              {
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
                      "name": "l",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 504,
                      "end": 505
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSStringKeyword",
                        "start": 507,
                        "end": 513
                      },
                      "start": 505,
                      "end": 513
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 504,
                    "end": 513
                  }
                ],
                "start": 502,
                "end": 515
              }
            ],
            "start": 486,
            "end": 515
          },
          {
            "type": "TSIntersectionType",
            "types": [
              {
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
                      "name": "kind",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 524,
                      "end": 528
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "y",
                          "raw": "'y'",
                          "start": 530,
                          "end": 533
                        },
                        "start": 530,
                        "end": 533
                      },
                      "start": 528,
                      "end": 533
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 524,
                    "end": 533
                  }
                ],
                "start": 522,
                "end": 535
              },
              {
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
                      "name": "kind",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 540,
                      "end": 544
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSStringKeyword",
                        "start": 546,
                        "end": 552
                      },
                      "start": 544,
                      "end": 552
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 540,
                    "end": 553
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "m",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 554,
                      "end": 555
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSStringKeyword",
                        "start": 557,
                        "end": 563
                      },
                      "start": 555,
                      "end": 563
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 554,
                    "end": 563
                  }
                ],
                "start": 538,
                "end": 565
              }
            ],
            "start": 522,
            "end": 565
          },
          {
            "type": "TSIntersectionType",
            "types": [
              {
                "type": "TSStringKeyword",
                "start": 572,
                "end": 578
              },
              {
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
                      "name": "kind",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 583,
                      "end": 587
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "branded",
                          "raw": "'branded'",
                          "start": 589,
                          "end": 598
                        },
                        "start": 589,
                        "end": 598
                      },
                      "start": 587,
                      "end": 598
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 583,
                    "end": 598
                  }
                ],
                "start": 581,
                "end": 600
              }
            ],
            "start": 572,
            "end": 600
          }
        ],
        "start": 141,
        "end": 601
      },
      "declare": false,
      "start": 129,
      "end": 602
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R1",
        "optional": false,
        "typeAnnotation": null,
        "start": 609,
        "end": 611
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 614,
          "end": 621
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 622,
                "end": 624
              },
              "typeArguments": null,
              "start": 622,
              "end": 624
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 628,
                    "end": 632
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "NumE",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 634,
                          "end": 638
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "A",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 639,
                          "end": 640
                        },
                        "start": 634,
                        "end": 640
                      },
                      "typeArguments": null,
                      "start": 634,
                      "end": 640
                    },
                    "start": 632,
                    "end": 640
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 628,
                  "end": 640
                }
              ],
              "start": 626,
              "end": 642
            }
          ],
          "start": 621,
          "end": 643
        },
        "start": 614,
        "end": 643
      },
      "declare": false,
      "start": 604,
      "end": 644
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R2",
        "optional": false,
        "typeAnnotation": null,
        "start": 650,
        "end": 652
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 655,
          "end": 662
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 663,
                "end": 665
              },
              "typeArguments": null,
              "start": 663,
              "end": 665
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 669,
                    "end": 673
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 1,
                        "raw": "1",
                        "start": 675,
                        "end": 676
                      },
                      "start": 675,
                      "end": 676
                    },
                    "start": 673,
                    "end": 676
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 669,
                  "end": 676
                }
              ],
              "start": 667,
              "end": 678
            }
          ],
          "start": 662,
          "end": 679
        },
        "start": 655,
        "end": 679
      },
      "declare": false,
      "start": 645,
      "end": 680
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R3",
        "optional": false,
        "typeAnnotation": null,
        "start": 686,
        "end": 688
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 691,
          "end": 698
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 699,
                "end": 701
              },
              "typeArguments": null,
              "start": 699,
              "end": 701
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 705,
                    "end": 709
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "TSQualifiedName",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "StrE",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 711,
                          "end": 715
                        },
                        "right": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "A",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 716,
                          "end": 717
                        },
                        "start": 711,
                        "end": 717
                      },
                      "typeArguments": null,
                      "start": 711,
                      "end": 717
                    },
                    "start": 709,
                    "end": 717
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 705,
                  "end": 717
                }
              ],
              "start": 703,
              "end": 719
            }
          ],
          "start": 698,
          "end": 720
        },
        "start": 691,
        "end": 720
      },
      "declare": false,
      "start": 681,
      "end": 721
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R4",
        "optional": false,
        "typeAnnotation": null,
        "start": 727,
        "end": 729
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 732,
          "end": 739
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 740,
                "end": 742
              },
              "typeArguments": null,
              "start": 740,
              "end": 742
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 746,
                    "end": 750
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "b",
                        "raw": "'b'",
                        "start": 752,
                        "end": 755
                      },
                      "start": 752,
                      "end": 755
                    },
                    "start": 750,
                    "end": 755
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 746,
                  "end": 755
                }
              ],
              "start": 744,
              "end": 757
            }
          ],
          "start": 739,
          "end": 758
        },
        "start": 732,
        "end": 758
      },
      "declare": false,
      "start": 722,
      "end": 759
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R5",
        "optional": false,
        "typeAnnotation": null,
        "start": 765,
        "end": 767
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 770,
          "end": 777
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 778,
                "end": 780
              },
              "typeArguments": null,
              "start": 778,
              "end": 780
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 784,
                    "end": 788
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "sym1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 797,
                        "end": 801
                      },
                      "typeArguments": null,
                      "start": 790,
                      "end": 801
                    },
                    "start": 788,
                    "end": 801
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 784,
                  "end": 801
                }
              ],
              "start": 782,
              "end": 803
            }
          ],
          "start": 777,
          "end": 804
        },
        "start": 770,
        "end": 804
      },
      "declare": false,
      "start": 760,
      "end": 805
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R6",
        "optional": false,
        "typeAnnotation": null,
        "start": 811,
        "end": 813
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 816,
          "end": 823
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 824,
                "end": 826
              },
              "typeArguments": null,
              "start": 824,
              "end": 826
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 830,
                    "end": 834
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeQuery",
                      "exprName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "sym2",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 843,
                        "end": 847
                      },
                      "typeArguments": null,
                      "start": 836,
                      "end": 847
                    },
                    "start": 834,
                    "end": 847
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 830,
                  "end": 847
                }
              ],
              "start": 828,
              "end": 849
            }
          ],
          "start": 823,
          "end": 850
        },
        "start": 816,
        "end": 850
      },
      "declare": false,
      "start": 806,
      "end": 851
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R7",
        "optional": false,
        "typeAnnotation": null,
        "start": 857,
        "end": 859
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 862,
          "end": 869
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 870,
                "end": 872
              },
              "typeArguments": null,
              "start": 870,
              "end": 872
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 876,
                    "end": 880
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 882,
                      "end": 889
                    },
                    "start": 880,
                    "end": 889
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 876,
                  "end": 889
                }
              ],
              "start": 874,
              "end": 891
            }
          ],
          "start": 869,
          "end": 892
        },
        "start": 862,
        "end": 892
      },
      "declare": false,
      "start": 852,
      "end": 893
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R8",
        "optional": false,
        "typeAnnotation": null,
        "start": 899,
        "end": 901
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 904,
          "end": 911
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 912,
                "end": 914
              },
              "typeArguments": null,
              "start": 912,
              "end": 914
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 918,
                    "end": 922
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNullKeyword",
                      "start": 924,
                      "end": 928
                    },
                    "start": 922,
                    "end": 928
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 918,
                  "end": 928
                }
              ],
              "start": 916,
              "end": 930
            }
          ],
          "start": 911,
          "end": 931
        },
        "start": 904,
        "end": 931
      },
      "declare": false,
      "start": 894,
      "end": 932
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R9",
        "optional": false,
        "typeAnnotation": null,
        "start": 938,
        "end": 940
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 943,
          "end": 950
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 951,
                "end": 953
              },
              "typeArguments": null,
              "start": 951,
              "end": 953
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 957,
                    "end": 961
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSUndefinedKeyword",
                      "start": 963,
                      "end": 972
                    },
                    "start": 961,
                    "end": 972
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 957,
                  "end": 972
                }
              ],
              "start": 955,
              "end": 974
            }
          ],
          "start": 950,
          "end": 975
        },
        "start": 943,
        "end": 975
      },
      "declare": false,
      "start": 933,
      "end": 976
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R10",
        "optional": false,
        "typeAnnotation": null,
        "start": 982,
        "end": 985
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 988,
          "end": 995
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 996,
                "end": 998
              },
              "typeArguments": null,
              "start": 996,
              "end": 998
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1002,
                    "end": 1006
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNeverKeyword",
                      "start": 1008,
                      "end": 1013
                    },
                    "start": 1006,
                    "end": 1013
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1002,
                  "end": 1013
                }
              ],
              "start": 1000,
              "end": 1015
            }
          ],
          "start": 995,
          "end": 1016
        },
        "start": 988,
        "end": 1016
      },
      "declare": false,
      "start": 977,
      "end": 1017
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R11",
        "optional": false,
        "typeAnnotation": null,
        "start": 1023,
        "end": 1026
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1029,
          "end": 1036
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1037,
                "end": 1039
              },
              "typeArguments": null,
              "start": 1037,
              "end": 1039
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1043,
                    "end": 1047
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "opt",
                        "raw": "'opt'",
                        "start": 1049,
                        "end": 1054
                      },
                      "start": 1049,
                      "end": 1054
                    },
                    "start": 1047,
                    "end": 1054
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1043,
                  "end": 1054
                }
              ],
              "start": 1041,
              "end": 1056
            }
          ],
          "start": 1036,
          "end": 1057
        },
        "start": 1029,
        "end": 1057
      },
      "declare": false,
      "start": 1018,
      "end": 1058
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R12",
        "optional": false,
        "typeAnnotation": null,
        "start": 1064,
        "end": 1067
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1070,
          "end": 1077
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1078,
                "end": 1080
              },
              "typeArguments": null,
              "start": 1078,
              "end": 1080
            },
            {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": true,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1084,
                    "end": 1088
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "opt",
                        "raw": "'opt'",
                        "start": 1091,
                        "end": 1096
                      },
                      "start": 1091,
                      "end": 1096
                    },
                    "start": 1089,
                    "end": 1096
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1084,
                  "end": 1096
                }
              ],
              "start": 1082,
              "end": 1098
            }
          ],
          "start": 1077,
          "end": 1099
        },
        "start": 1070,
        "end": 1099
      },
      "declare": false,
      "start": 1059,
      "end": 1100
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R13",
        "optional": false,
        "typeAnnotation": null,
        "start": 1106,
        "end": 1109
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1112,
          "end": 1119
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1120,
                "end": 1122
              },
              "typeArguments": null,
              "start": 1120,
              "end": 1122
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1126,
                    "end": 1130
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "x",
                        "raw": "'x'",
                        "start": 1132,
                        "end": 1135
                      },
                      "start": 1132,
                      "end": 1135
                    },
                    "start": 1130,
                    "end": 1135
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1126,
                  "end": 1135
                }
              ],
              "start": 1124,
              "end": 1137
            }
          ],
          "start": 1119,
          "end": 1138
        },
        "start": 1112,
        "end": 1138
      },
      "declare": false,
      "start": 1101,
      "end": 1139
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R14",
        "optional": false,
        "typeAnnotation": null,
        "start": 1145,
        "end": 1148
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1151,
          "end": 1158
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1159,
                "end": 1161
              },
              "typeArguments": null,
              "start": 1159,
              "end": 1161
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1165,
                    "end": 1169
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "y",
                        "raw": "'y'",
                        "start": 1171,
                        "end": 1174
                      },
                      "start": 1171,
                      "end": 1174
                    },
                    "start": 1169,
                    "end": 1174
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1165,
                  "end": 1175
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "m",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1176,
                    "end": 1177
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1179,
                      "end": 1185
                    },
                    "start": 1177,
                    "end": 1185
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1176,
                  "end": 1185
                }
              ],
              "start": 1163,
              "end": 1187
            }
          ],
          "start": 1158,
          "end": 1188
        },
        "start": 1151,
        "end": 1188
      },
      "declare": false,
      "start": 1140,
      "end": 1189
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R15",
        "optional": false,
        "typeAnnotation": null,
        "start": 1195,
        "end": 1198
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1201,
          "end": 1208
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1209,
                "end": 1211
              },
              "typeArguments": null,
              "start": 1209,
              "end": 1211
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1215,
                    "end": 1219
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "branded",
                        "raw": "'branded'",
                        "start": 1221,
                        "end": 1230
                      },
                      "start": 1221,
                      "end": 1230
                    },
                    "start": 1219,
                    "end": 1230
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1215,
                  "end": 1230
                }
              ],
              "start": 1213,
              "end": 1232
            }
          ],
          "start": 1208,
          "end": 1233
        },
        "start": 1201,
        "end": 1233
      },
      "declare": false,
      "start": 1190,
      "end": 1234
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R16",
        "optional": false,
        "typeAnnotation": null,
        "start": 1240,
        "end": 1243
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Exclude",
          "optional": false,
          "typeAnnotation": null,
          "start": 1246,
          "end": 1253
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1254,
                "end": 1256
              },
              "typeArguments": null,
              "start": 1254,
              "end": 1256
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1260,
                    "end": 1264
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "a",
                            "raw": "'a'",
                            "start": 1266,
                            "end": 1269
                          },
                          "start": 1266,
                          "end": 1269
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "x",
                            "raw": "'x'",
                            "start": 1272,
                            "end": 1275
                          },
                          "start": 1272,
                          "end": 1275
                        }
                      ],
                      "start": 1266,
                      "end": 1275
                    },
                    "start": 1264,
                    "end": 1275
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1260,
                  "end": 1275
                }
              ],
              "start": 1258,
              "end": 1277
            }
          ],
          "start": 1253,
          "end": 1278
        },
        "start": 1246,
        "end": 1278
      },
      "declare": false,
      "start": 1235,
      "end": 1279
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R17",
        "optional": false,
        "typeAnnotation": null,
        "start": 1285,
        "end": 1288
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Exclude",
          "optional": false,
          "typeAnnotation": null,
          "start": 1291,
          "end": 1298
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1299,
                "end": 1301
              },
              "typeArguments": null,
              "start": 1299,
              "end": 1301
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1305,
                    "end": 1309
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1311,
                      "end": 1317
                    },
                    "start": 1309,
                    "end": 1317
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1305,
                  "end": 1317
                }
              ],
              "start": 1303,
              "end": 1319
            }
          ],
          "start": 1298,
          "end": 1320
        },
        "start": 1291,
        "end": 1320
      },
      "declare": false,
      "start": 1280,
      "end": 1321
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R18",
        "optional": false,
        "typeAnnotation": null,
        "start": 1327,
        "end": 1330
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1333,
          "end": 1340
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1341,
                "end": 1343
              },
              "typeArguments": null,
              "start": 1341,
              "end": 1343
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1347,
                    "end": 1351
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNumberKeyword",
                      "start": 1353,
                      "end": 1359
                    },
                    "start": 1351,
                    "end": 1359
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1347,
                  "end": 1359
                }
              ],
              "start": 1345,
              "end": 1361
            }
          ],
          "start": 1340,
          "end": 1362
        },
        "start": 1333,
        "end": 1362
      },
      "declare": false,
      "start": 1322,
      "end": 1363
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R19",
        "optional": false,
        "typeAnnotation": null,
        "start": 1369,
        "end": 1372
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1375,
          "end": 1382
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1383,
                "end": 1385
              },
              "typeArguments": null,
              "start": 1383,
              "end": 1385
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1389,
                    "end": 1393
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 1395,
                            "end": 1396
                          },
                          "start": 1395,
                          "end": 1396
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 2,
                            "raw": "2",
                            "start": 1399,
                            "end": 1400
                          },
                          "start": 1399,
                          "end": 1400
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "a",
                            "raw": "'a'",
                            "start": 1403,
                            "end": 1406
                          },
                          "start": 1403,
                          "end": 1406
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "b",
                            "raw": "'b'",
                            "start": 1409,
                            "end": 1412
                          },
                          "start": 1409,
                          "end": 1412
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "x",
                            "raw": "'x'",
                            "start": 1415,
                            "end": 1418
                          },
                          "start": 1415,
                          "end": 1418
                        }
                      ],
                      "start": 1395,
                      "end": 1418
                    },
                    "start": 1393,
                    "end": 1418
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1389,
                  "end": 1418
                }
              ],
              "start": 1387,
              "end": 1420
            }
          ],
          "start": 1382,
          "end": 1421
        },
        "start": 1375,
        "end": 1421
      },
      "declare": false,
      "start": 1364,
      "end": 1422
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R20",
        "optional": false,
        "typeAnnotation": null,
        "start": 1428,
        "end": 1431
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1434,
          "end": 1441
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1442,
                "end": 1444
              },
              "typeArguments": null,
              "start": 1442,
              "end": 1444
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1448,
                    "end": 1452
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "a",
                        "raw": "'a'",
                        "start": 1454,
                        "end": 1457
                      },
                      "start": 1454,
                      "end": 1457
                    },
                    "start": 1452,
                    "end": 1457
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1448,
                  "end": 1458
                },
                {
                  "type": "TSIndexSignature",
                  "parameters": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "k",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSStringKeyword",
                          "start": 1463,
                          "end": 1469
                        },
                        "start": 1461,
                        "end": 1469
                      },
                      "start": 1460,
                      "end": 1469
                    }
                  ],
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSUnknownKeyword",
                      "start": 1472,
                      "end": 1479
                    },
                    "start": 1470,
                    "end": 1479
                  },
                  "readonly": false,
                  "static": false,
                  "accessibility": null,
                  "start": 1459,
                  "end": 1479
                }
              ],
              "start": 1446,
              "end": 1481
            }
          ],
          "start": 1441,
          "end": 1482
        },
        "start": 1434,
        "end": 1482
      },
      "declare": false,
      "start": 1423,
      "end": 1483
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R21",
        "optional": false,
        "typeAnnotation": null,
        "start": 1489,
        "end": 1492
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 1495,
          "end": 1502
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1503,
                "end": 1505
              },
              "typeArguments": null,
              "start": 1503,
              "end": 1505
            },
            {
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
                    "name": "d",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1509,
                    "end": 1510
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSStringKeyword",
                      "start": 1512,
                      "end": 1518
                    },
                    "start": 1510,
                    "end": 1518
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1509,
                  "end": 1519
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1520,
                    "end": 1524
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "a",
                        "raw": "'a'",
                        "start": 1526,
                        "end": 1529
                      },
                      "start": 1526,
                      "end": 1529
                    },
                    "start": 1524,
                    "end": 1529
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1520,
                  "end": 1529
                }
              ],
              "start": 1507,
              "end": 1531
            }
          ],
          "start": 1502,
          "end": 1532
        },
        "start": 1495,
        "end": 1532
      },
      "declare": false,
      "start": 1484,
      "end": 1533
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Classify",
        "optional": false,
        "typeAnnotation": null,
        "start": 1540,
        "end": 1548
      },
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
              "start": 1549,
              "end": 1550
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1549,
            "end": 1550
          }
        ],
        "start": 1548,
        "end": 1551
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 1554,
            "end": 1555
          },
          "typeArguments": null,
          "start": 1554,
          "end": 1555
        },
        "extendsType": {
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
                "name": "kind",
                "optional": false,
                "typeAnnotation": null,
                "start": 1566,
                "end": 1570
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": 1,
                    "raw": "1",
                    "start": 1572,
                    "end": 1573
                  },
                  "start": 1572,
                  "end": 1573
                },
                "start": 1570,
                "end": 1573
              },
              "accessibility": null,
              "static": false,
              "start": 1566,
              "end": 1573
            }
          ],
          "start": 1564,
          "end": 1575
        },
        "trueType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": "one",
            "raw": "'one'",
            "start": 1578,
            "end": 1583
          },
          "start": 1578,
          "end": 1583
        },
        "falseType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 1586,
              "end": 1587
            },
            "typeArguments": null,
            "start": 1586,
            "end": 1587
          },
          "extendsType": {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1598,
                  "end": 1602
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "a",
                      "raw": "'a'",
                      "start": 1604,
                      "end": 1607
                    },
                    "start": 1604,
                    "end": 1607
                  },
                  "start": 1602,
                  "end": 1607
                },
                "accessibility": null,
                "static": false,
                "start": 1598,
                "end": 1607
              }
            ],
            "start": 1596,
            "end": 1609
          },
          "trueType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "letter",
              "raw": "'letter'",
              "start": 1612,
              "end": 1620
            },
            "start": 1612,
            "end": 1620
          },
          "falseType": {
            "type": "TSConditionalType",
            "checkType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 1623,
                "end": 1624
              },
              "typeArguments": null,
              "start": 1623,
              "end": 1624
            },
            "extendsType": {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1635,
                    "end": 1639
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": true,
                        "raw": "true",
                        "start": 1641,
                        "end": 1645
                      },
                      "start": 1641,
                      "end": 1645
                    },
                    "start": 1639,
                    "end": 1645
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1635,
                  "end": 1645
                }
              ],
              "start": 1633,
              "end": 1647
            },
            "trueType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "yes",
                "raw": "'yes'",
                "start": 1650,
                "end": 1655
              },
              "start": 1650,
              "end": 1655
            },
            "falseType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "other",
                "raw": "'other'",
                "start": 1658,
                "end": 1665
              },
              "start": 1658,
              "end": 1665
            },
            "start": 1623,
            "end": 1665
          },
          "start": 1586,
          "end": 1665
        },
        "start": 1554,
        "end": 1665
      },
      "declare": false,
      "start": 1535,
      "end": 1666
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R22",
        "optional": false,
        "typeAnnotation": null,
        "start": 1672,
        "end": 1675
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Classify",
          "optional": false,
          "typeAnnotation": null,
          "start": 1678,
          "end": 1686
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1687,
                "end": 1689
              },
              "typeArguments": null,
              "start": 1687,
              "end": 1689
            }
          ],
          "start": 1686,
          "end": 1690
        },
        "start": 1678,
        "end": 1690
      },
      "declare": false,
      "start": 1667,
      "end": 1691
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "PickKind",
        "optional": false,
        "typeAnnotation": null,
        "start": 1697,
        "end": 1705
      },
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
              "start": 1706,
              "end": 1707
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1706,
            "end": 1707
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 1709,
              "end": 1710
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1709,
            "end": 1710
          }
        ],
        "start": 1705,
        "end": 1711
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 1714,
            "end": 1715
          },
          "typeArguments": null,
          "start": 1714,
          "end": 1715
        },
        "extendsType": {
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
                "name": "kind",
                "optional": false,
                "typeAnnotation": null,
                "start": 1726,
                "end": 1730
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "K",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1732,
                    "end": 1733
                  },
                  "typeArguments": null,
                  "start": 1732,
                  "end": 1733
                },
                "start": 1730,
                "end": 1733
              },
              "accessibility": null,
              "static": false,
              "start": 1726,
              "end": 1733
            }
          ],
          "start": 1724,
          "end": 1735
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 1738,
            "end": 1739
          },
          "typeArguments": null,
          "start": 1738,
          "end": 1739
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 1742,
          "end": 1747
        },
        "start": 1714,
        "end": 1747
      },
      "declare": false,
      "start": 1692,
      "end": 1748
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R23",
        "optional": false,
        "typeAnnotation": null,
        "start": 1754,
        "end": 1757
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "PickKind",
          "optional": false,
          "typeAnnotation": null,
          "start": 1760,
          "end": 1768
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1769,
                "end": 1771
              },
              "typeArguments": null,
              "start": 1769,
              "end": 1771
            },
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": 2,
                "raw": "2",
                "start": 1773,
                "end": 1774
              },
              "start": 1773,
              "end": 1774
            }
          ],
          "start": 1768,
          "end": 1775
        },
        "start": 1760,
        "end": 1775
      },
      "declare": false,
      "start": 1749,
      "end": 1776
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Payload",
        "optional": false,
        "typeAnnotation": null,
        "start": 1782,
        "end": 1789
      },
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
              "start": 1790,
              "end": 1791
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1790,
            "end": 1791
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 1793,
              "end": 1794
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1793,
            "end": 1794
          }
        ],
        "start": 1789,
        "end": 1795
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "T",
            "optional": false,
            "typeAnnotation": null,
            "start": 1798,
            "end": 1799
          },
          "typeArguments": null,
          "start": 1798,
          "end": 1799
        },
        "extendsType": {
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
                "name": "kind",
                "optional": false,
                "typeAnnotation": null,
                "start": 1810,
                "end": 1814
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "K",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1816,
                    "end": 1817
                  },
                  "typeArguments": null,
                  "start": 1816,
                  "end": 1817
                },
                "start": 1814,
                "end": 1817
              },
              "accessibility": null,
              "static": false,
              "start": 1810,
              "end": 1817
            }
          ],
          "start": 1808,
          "end": 1819
        },
        "trueType": {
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
                "name": "wrapped",
                "optional": false,
                "typeAnnotation": null,
                "start": 1824,
                "end": 1831
              },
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
                    "start": 1833,
                    "end": 1834
                  },
                  "typeArguments": null,
                  "start": 1833,
                  "end": 1834
                },
                "start": 1831,
                "end": 1834
              },
              "accessibility": null,
              "static": false,
              "start": 1824,
              "end": 1834
            }
          ],
          "start": 1822,
          "end": 1836
        },
        "falseType": {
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
                "name": "other",
                "optional": false,
                "typeAnnotation": null,
                "start": 1841,
                "end": 1846
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSIndexedAccessType",
                  "objectType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1848,
                      "end": 1849
                    },
                    "typeArguments": null,
                    "start": 1848,
                    "end": 1849
                  },
                  "indexType": {
                    "type": "TSIntersectionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "kind",
                          "raw": "'kind'",
                          "start": 1850,
                          "end": 1856
                        },
                        "start": 1850,
                        "end": 1856
                      },
                      {
                        "type": "TSTypeOperator",
                        "operator": "keyof",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1865,
                            "end": 1866
                          },
                          "typeArguments": null,
                          "start": 1865,
                          "end": 1866
                        },
                        "start": 1859,
                        "end": 1866
                      }
                    ],
                    "start": 1850,
                    "end": 1866
                  },
                  "start": 1848,
                  "end": 1867
                },
                "start": 1846,
                "end": 1867
              },
              "accessibility": null,
              "static": false,
              "start": 1841,
              "end": 1867
            }
          ],
          "start": 1839,
          "end": 1869
        },
        "start": 1798,
        "end": 1869
      },
      "declare": false,
      "start": 1777,
      "end": 1870
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R24",
        "optional": false,
        "typeAnnotation": null,
        "start": 1876,
        "end": 1879
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Payload",
          "optional": false,
          "typeAnnotation": null,
          "start": 1882,
          "end": 1889
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U1",
                "optional": false,
                "typeAnnotation": null,
                "start": 1890,
                "end": 1892
              },
              "typeArguments": null,
              "start": 1890,
              "end": 1892
            },
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "a",
                "raw": "'a'",
                "start": 1894,
                "end": 1897
              },
              "start": 1894,
              "end": 1897
            }
          ],
          "start": 1889,
          "end": 1898
        },
        "start": 1882,
        "end": 1898
      },
      "declare": false,
      "start": 1871,
      "end": 1899
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Priv",
        "optional": false,
        "typeAnnotation": null,
        "start": 1907,
        "end": 1911
      },
      "typeParameters": null,
      "superClass": null,
      "superTypeArguments": null,
      "implements": [],
      "body": {
        "type": "ClassBody",
        "body": [
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "p",
              "optional": false,
              "typeAnnotation": null,
              "start": 1922,
              "end": 1923
            },
            "typeAnnotation": null,
            "value": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 1926,
              "end": 1927
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": "private",
            "start": 1914,
            "end": 1928
          },
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "kind",
              "optional": false,
              "typeAnnotation": null,
              "start": 1929,
              "end": 1933
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "cls",
                  "raw": "'cls'",
                  "start": 1935,
                  "end": 1940
                },
                "start": 1935,
                "end": 1940
              },
              "start": 1933,
              "end": 1940
            },
            "value": {
              "type": "Literal",
              "value": "cls",
              "raw": "'cls'",
              "start": 1943,
              "end": 1948
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": null,
            "start": 1929,
            "end": 1949
          }
        ],
        "start": 1912,
        "end": 1951
      },
      "abstract": false,
      "declare": false,
      "start": 1901,
      "end": 1951
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Prot",
        "optional": false,
        "typeAnnotation": null,
        "start": 1958,
        "end": 1962
      },
      "typeParameters": null,
      "superClass": null,
      "superTypeArguments": null,
      "implements": [],
      "body": {
        "type": "ClassBody",
        "body": [
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "q",
              "optional": false,
              "typeAnnotation": null,
              "start": 1975,
              "end": 1976
            },
            "typeAnnotation": null,
            "value": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 1979,
              "end": 1980
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": "protected",
            "start": 1965,
            "end": 1981
          },
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "kind",
              "optional": false,
              "typeAnnotation": null,
              "start": 1982,
              "end": 1986
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "cls2",
                  "raw": "'cls2'",
                  "start": 1988,
                  "end": 1994
                },
                "start": 1988,
                "end": 1994
              },
              "start": 1986,
              "end": 1994
            },
            "value": {
              "type": "Literal",
              "value": "cls2",
              "raw": "'cls2'",
              "start": 1997,
              "end": 2003
            },
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": false,
            "accessibility": null,
            "start": 1982,
            "end": 2004
          }
        ],
        "start": 1963,
        "end": 2006
      },
      "abstract": false,
      "declare": false,
      "start": 1952,
      "end": 2006
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U2",
        "optional": false,
        "typeAnnotation": null,
        "start": 2012,
        "end": 2014
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSUnionType",
        "types": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Priv",
              "optional": false,
              "typeAnnotation": null,
              "start": 2017,
              "end": 2021
            },
            "typeArguments": null,
            "start": 2017,
            "end": 2021
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Prot",
              "optional": false,
              "typeAnnotation": null,
              "start": 2024,
              "end": 2028
            },
            "typeArguments": null,
            "start": 2024,
            "end": 2028
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2033,
                  "end": 2037
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "cls",
                      "raw": "'cls'",
                      "start": 2039,
                      "end": 2044
                    },
                    "start": 2039,
                    "end": 2044
                  },
                  "start": 2037,
                  "end": 2044
                },
                "accessibility": null,
                "static": false,
                "start": 2033,
                "end": 2045
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "p",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2046,
                  "end": 2047
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSNumberKeyword",
                    "start": 2049,
                    "end": 2055
                  },
                  "start": 2047,
                  "end": 2055
                },
                "accessibility": null,
                "static": false,
                "start": 2046,
                "end": 2055
              }
            ],
            "start": 2031,
            "end": 2057
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2062,
                  "end": 2066
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "cls2",
                      "raw": "'cls2'",
                      "start": 2068,
                      "end": 2074
                    },
                    "start": 2068,
                    "end": 2074
                  },
                  "start": 2066,
                  "end": 2074
                },
                "accessibility": null,
                "static": false,
                "start": 2062,
                "end": 2075
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "q",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2076,
                  "end": 2077
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSNumberKeyword",
                    "start": 2079,
                    "end": 2085
                  },
                  "start": 2077,
                  "end": 2085
                },
                "accessibility": null,
                "static": false,
                "start": 2076,
                "end": 2085
              }
            ],
            "start": 2060,
            "end": 2087
          }
        ],
        "start": 2017,
        "end": 2087
      },
      "declare": false,
      "start": 2007,
      "end": 2088
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R25",
        "optional": false,
        "typeAnnotation": null,
        "start": 2094,
        "end": 2097
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 2100,
          "end": 2107
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U2",
                "optional": false,
                "typeAnnotation": null,
                "start": 2108,
                "end": 2110
              },
              "typeArguments": null,
              "start": 2108,
              "end": 2110
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Priv",
                "optional": false,
                "typeAnnotation": null,
                "start": 2112,
                "end": 2116
              },
              "typeArguments": null,
              "start": 2112,
              "end": 2116
            }
          ],
          "start": 2107,
          "end": 2117
        },
        "start": 2100,
        "end": 2117
      },
      "declare": false,
      "start": 2089,
      "end": 2118
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R26",
        "optional": false,
        "typeAnnotation": null,
        "start": 2124,
        "end": 2127
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 2130,
          "end": 2137
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U2",
                "optional": false,
                "typeAnnotation": null,
                "start": 2138,
                "end": 2140
              },
              "typeArguments": null,
              "start": 2138,
              "end": 2140
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Prot",
                "optional": false,
                "typeAnnotation": null,
                "start": 2142,
                "end": 2146
              },
              "typeArguments": null,
              "start": 2142,
              "end": 2146
            }
          ],
          "start": 2137,
          "end": 2147
        },
        "start": 2130,
        "end": 2147
      },
      "declare": false,
      "start": 2119,
      "end": 2148
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R27",
        "optional": false,
        "typeAnnotation": null,
        "start": 2154,
        "end": 2157
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 2160,
          "end": 2167
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U2",
                "optional": false,
                "typeAnnotation": null,
                "start": 2168,
                "end": 2170
              },
              "typeArguments": null,
              "start": 2168,
              "end": 2170
            },
            {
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
                    "name": "kind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2174,
                    "end": 2178
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "cls",
                        "raw": "'cls'",
                        "start": 2180,
                        "end": 2185
                      },
                      "start": 2180,
                      "end": 2185
                    },
                    "start": 2178,
                    "end": 2185
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2174,
                  "end": 2185
                }
              ],
              "start": 2172,
              "end": 2187
            }
          ],
          "start": 2167,
          "end": 2188
        },
        "start": 2160,
        "end": 2188
      },
      "declare": false,
      "start": 2149,
      "end": 2189
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Tagged",
        "optional": false,
        "typeAnnotation": null,
        "start": 2196,
        "end": 2202
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 2203,
              "end": 2204
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 2213,
              "end": 2219
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 2203,
            "end": 2219
          }
        ],
        "start": 2202,
        "end": 2220
      },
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
              "name": "kind",
              "optional": false,
              "typeAnnotation": null,
              "start": 2225,
              "end": 2229
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2231,
                  "end": 2232
                },
                "typeArguments": null,
                "start": 2231,
                "end": 2232
              },
              "start": 2229,
              "end": 2232
            },
            "accessibility": null,
            "static": false,
            "start": 2225,
            "end": 2233
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "tag",
              "optional": false,
              "typeAnnotation": null,
              "start": 2234,
              "end": 2237
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 2239,
                  "end": 2243
                },
                "start": 2239,
                "end": 2243
              },
              "start": 2237,
              "end": 2243
            },
            "accessibility": null,
            "static": false,
            "start": 2234,
            "end": 2243
          }
        ],
        "start": 2223,
        "end": 2245
      },
      "declare": false,
      "start": 2191,
      "end": 2246
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "U3",
        "optional": false,
        "typeAnnotation": null,
        "start": 2252,
        "end": 2254
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSUnionType",
        "types": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Tagged",
              "optional": false,
              "typeAnnotation": null,
              "start": 2257,
              "end": 2263
            },
            "typeArguments": {
              "type": "TSTypeParameterInstantiation",
              "params": [
                {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "a",
                    "raw": "'a'",
                    "start": 2264,
                    "end": 2267
                  },
                  "start": 2264,
                  "end": 2267
                }
              ],
              "start": 2263,
              "end": 2268
            },
            "start": 2257,
            "end": 2268
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Tagged",
              "optional": false,
              "typeAnnotation": null,
              "start": 2271,
              "end": 2277
            },
            "typeArguments": {
              "type": "TSTypeParameterInstantiation",
              "params": [
                {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "b",
                    "raw": "'b'",
                    "start": 2278,
                    "end": 2281
                  },
                  "start": 2278,
                  "end": 2281
                }
              ],
              "start": 2277,
              "end": 2282
            },
            "start": 2271,
            "end": 2282
          },
          {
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
                  "name": "kind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2287,
                  "end": 2291
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "c",
                      "raw": "'c'",
                      "start": 2293,
                      "end": 2296
                    },
                    "start": 2293,
                    "end": 2296
                  },
                  "start": 2291,
                  "end": 2296
                },
                "accessibility": null,
                "static": false,
                "start": 2287,
                "end": 2297
              },
              {
                "type": "TSPropertySignature",
                "computed": false,
                "optional": false,
                "readonly": false,
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "tag",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2298,
                  "end": 2301
                },
                "typeAnnotation": {
                  "type": "TSTypeAnnotation",
                  "typeAnnotation": {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": true,
                      "raw": "true",
                      "start": 2303,
                      "end": 2307
                    },
                    "start": 2303,
                    "end": 2307
                  },
                  "start": 2301,
                  "end": 2307
                },
                "accessibility": null,
                "static": false,
                "start": 2298,
                "end": 2307
              }
            ],
            "start": 2285,
            "end": 2309
          }
        ],
        "start": 2257,
        "end": 2309
      },
      "declare": false,
      "start": 2247,
      "end": 2310
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R28",
        "optional": false,
        "typeAnnotation": null,
        "start": 2316,
        "end": 2319
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 2322,
          "end": 2329
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U3",
                "optional": false,
                "typeAnnotation": null,
                "start": 2330,
                "end": 2332
              },
              "typeArguments": null,
              "start": 2330,
              "end": 2332
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Tagged",
                "optional": false,
                "typeAnnotation": null,
                "start": 2334,
                "end": 2340
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "a",
                      "raw": "'a'",
                      "start": 2341,
                      "end": 2344
                    },
                    "start": 2341,
                    "end": 2344
                  }
                ],
                "start": 2340,
                "end": 2345
              },
              "start": 2334,
              "end": 2345
            }
          ],
          "start": 2329,
          "end": 2346
        },
        "start": 2322,
        "end": 2346
      },
      "declare": false,
      "start": 2311,
      "end": 2347
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "R29",
        "optional": false,
        "typeAnnotation": null,
        "start": 2353,
        "end": 2356
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Extract",
          "optional": false,
          "typeAnnotation": null,
          "start": 2359,
          "end": 2366
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "U3",
                "optional": false,
                "typeAnnotation": null,
                "start": 2367,
                "end": 2369
              },
              "typeArguments": null,
              "start": 2367,
              "end": 2369
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Tagged",
                "optional": false,
                "typeAnnotation": null,
                "start": 2371,
                "end": 2377
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "c",
                      "raw": "'c'",
                      "start": 2378,
                      "end": 2381
                    },
                    "start": 2378,
                    "end": 2381
                  }
                ],
                "start": 2377,
                "end": 2382
              },
              "start": 2371,
              "end": 2382
            }
          ],
          "start": 2366,
          "end": 2383
        },
        "start": 2359,
        "end": 2383
      },
      "declare": false,
      "start": 2348,
      "end": 2384
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ByKind",
        "optional": false,
        "typeAnnotation": null,
        "start": 2391,
        "end": 2397
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSMappedType",
        "key": {
          "type": "Identifier",
          "decorators": [],
          "name": "K",
          "optional": false,
          "typeAnnotation": null,
          "start": 2403,
          "end": 2404
        },
        "constraint": {
          "type": "TSUnionType",
          "types": [
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "a",
                "raw": "'a'",
                "start": 2408,
                "end": 2411
              },
              "start": 2408,
              "end": 2411
            },
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "x",
                "raw": "'x'",
                "start": 2414,
                "end": 2417
              },
              "start": 2414,
              "end": 2417
            },
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "y",
                "raw": "'y'",
                "start": 2420,
                "end": 2423
              },
              "start": 2420,
              "end": 2423
            },
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "opt",
                "raw": "'opt'",
                "start": 2426,
                "end": 2431
              },
              "start": 2426,
              "end": 2431
            },
            {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "b",
                "raw": "'b'",
                "start": 2434,
                "end": 2437
              },
              "start": 2434,
              "end": 2437
            }
          ],
          "start": 2408,
          "end": 2437
        },
        "nameType": null,
        "typeAnnotation": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "Extract",
            "optional": false,
            "typeAnnotation": null,
            "start": 2440,
            "end": 2447
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "U1",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2448,
                  "end": 2450
                },
                "typeArguments": null,
                "start": 2448,
                "end": 2450
              },
              {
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
                      "name": "kind",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2454,
                      "end": 2458
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "K",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2460,
                          "end": 2461
                        },
                        "typeArguments": null,
                        "start": 2460,
                        "end": 2461
                      },
                      "start": 2458,
                      "end": 2461
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 2454,
                    "end": 2461
                  }
                ],
                "start": 2452,
                "end": 2463
              }
            ],
            "start": 2447,
            "end": 2464
          },
          "start": 2440,
          "end": 2464
        },
        "optional": false,
        "readonly": null,
        "start": 2400,
        "end": 2466
      },
      "declare": false,
      "start": 2386,
      "end": 2467
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "show",
        "optional": false,
        "typeAnnotation": null,
        "start": 2486,
        "end": 2490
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
              "start": 2491,
              "end": 2492
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 2491,
            "end": 2492
          }
        ],
        "start": 2490,
        "end": 2493
      },
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "x",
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
                "start": 2497,
                "end": 2498
              },
              "typeArguments": null,
              "start": 2497,
              "end": 2498
            },
            "start": 2495,
            "end": 2498
          },
          "start": 2494,
          "end": 2498
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSVoidKeyword",
          "start": 2501,
          "end": 2505
        },
        "start": 2499,
        "end": 2505
      },
      "body": null,
      "expression": false,
      "start": 2469,
      "end": 2506
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Nope",
        "optional": false,
        "typeAnnotation": null,
        "start": 2512,
        "end": 2516
      },
      "typeParameters": null,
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
              "name": "nope",
              "optional": false,
              "typeAnnotation": null,
              "start": 2521,
              "end": 2525
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 2527,
                  "end": 2531
                },
                "start": 2527,
                "end": 2531
              },
              "start": 2525,
              "end": 2531
            },
            "accessibility": null,
            "static": false,
            "start": 2521,
            "end": 2531
          }
        ],
        "start": 2519,
        "end": 2533
      },
      "declare": false,
      "start": 2507,
      "end": 2534
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2535,
          "end": 2539
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2540,
                "end": 2544
              },
              "typeArguments": null,
              "start": 2540,
              "end": 2544
            }
          ],
          "start": 2539,
          "end": 2545
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2546,
                "end": 2550
              },
              "start": 2546,
              "end": 2551
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R1",
                "optional": false,
                "typeAnnotation": null,
                "start": 2555,
                "end": 2557
              },
              "typeArguments": null,
              "start": 2555,
              "end": 2557
            },
            "start": 2546,
            "end": 2557
          }
        ],
        "optional": false,
        "start": 2535,
        "end": 2558
      },
      "directive": null,
      "start": 2535,
      "end": 2559
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2560,
          "end": 2564
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2565,
                "end": 2569
              },
              "typeArguments": null,
              "start": 2565,
              "end": 2569
            }
          ],
          "start": 2564,
          "end": 2570
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2571,
                "end": 2575
              },
              "start": 2571,
              "end": 2576
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R1",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2580,
                  "end": 2582
                },
                "typeArguments": null,
                "start": 2580,
                "end": 2582
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 2583,
                      "end": 2589
                    },
                    "start": 2583,
                    "end": 2589
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2598,
                        "end": 2600
                      },
                      "typeArguments": null,
                      "start": 2598,
                      "end": 2600
                    },
                    "start": 2592,
                    "end": 2600
                  }
                ],
                "start": 2583,
                "end": 2600
              },
              "start": 2580,
              "end": 2601
            },
            "start": 2571,
            "end": 2601
          }
        ],
        "optional": false,
        "start": 2560,
        "end": 2602
      },
      "directive": null,
      "start": 2560,
      "end": 2603
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2604,
          "end": 2608
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2609,
                "end": 2613
              },
              "typeArguments": null,
              "start": 2609,
              "end": 2613
            }
          ],
          "start": 2608,
          "end": 2614
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2615,
                "end": 2619
              },
              "start": 2615,
              "end": 2620
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R2",
                "optional": false,
                "typeAnnotation": null,
                "start": 2624,
                "end": 2626
              },
              "typeArguments": null,
              "start": 2624,
              "end": 2626
            },
            "start": 2615,
            "end": 2626
          }
        ],
        "optional": false,
        "start": 2604,
        "end": 2627
      },
      "directive": null,
      "start": 2604,
      "end": 2628
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2629,
          "end": 2633
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2634,
                "end": 2638
              },
              "typeArguments": null,
              "start": 2634,
              "end": 2638
            }
          ],
          "start": 2633,
          "end": 2639
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2640,
                "end": 2644
              },
              "start": 2640,
              "end": 2645
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R2",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2649,
                  "end": 2651
                },
                "typeArguments": null,
                "start": 2649,
                "end": 2651
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 2652,
                      "end": 2658
                    },
                    "start": 2652,
                    "end": 2658
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R2",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2667,
                        "end": 2669
                      },
                      "typeArguments": null,
                      "start": 2667,
                      "end": 2669
                    },
                    "start": 2661,
                    "end": 2669
                  }
                ],
                "start": 2652,
                "end": 2669
              },
              "start": 2649,
              "end": 2670
            },
            "start": 2640,
            "end": 2670
          }
        ],
        "optional": false,
        "start": 2629,
        "end": 2671
      },
      "directive": null,
      "start": 2629,
      "end": 2672
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2673,
          "end": 2677
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2678,
                "end": 2682
              },
              "typeArguments": null,
              "start": 2678,
              "end": 2682
            }
          ],
          "start": 2677,
          "end": 2683
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2684,
                "end": 2688
              },
              "start": 2684,
              "end": 2689
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R3",
                "optional": false,
                "typeAnnotation": null,
                "start": 2693,
                "end": 2695
              },
              "typeArguments": null,
              "start": 2693,
              "end": 2695
            },
            "start": 2684,
            "end": 2695
          }
        ],
        "optional": false,
        "start": 2673,
        "end": 2696
      },
      "directive": null,
      "start": 2673,
      "end": 2697
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2698,
          "end": 2702
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2703,
                "end": 2707
              },
              "typeArguments": null,
              "start": 2703,
              "end": 2707
            }
          ],
          "start": 2702,
          "end": 2708
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2709,
                "end": 2713
              },
              "start": 2709,
              "end": 2714
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R3",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2718,
                  "end": 2720
                },
                "typeArguments": null,
                "start": 2718,
                "end": 2720
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 2721,
                      "end": 2727
                    },
                    "start": 2721,
                    "end": 2727
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R3",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2736,
                        "end": 2738
                      },
                      "typeArguments": null,
                      "start": 2736,
                      "end": 2738
                    },
                    "start": 2730,
                    "end": 2738
                  }
                ],
                "start": 2721,
                "end": 2738
              },
              "start": 2718,
              "end": 2739
            },
            "start": 2709,
            "end": 2739
          }
        ],
        "optional": false,
        "start": 2698,
        "end": 2740
      },
      "directive": null,
      "start": 2698,
      "end": 2741
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2742,
          "end": 2746
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2747,
                "end": 2751
              },
              "typeArguments": null,
              "start": 2747,
              "end": 2751
            }
          ],
          "start": 2746,
          "end": 2752
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2753,
                "end": 2757
              },
              "start": 2753,
              "end": 2758
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R4",
                "optional": false,
                "typeAnnotation": null,
                "start": 2762,
                "end": 2764
              },
              "typeArguments": null,
              "start": 2762,
              "end": 2764
            },
            "start": 2753,
            "end": 2764
          }
        ],
        "optional": false,
        "start": 2742,
        "end": 2765
      },
      "directive": null,
      "start": 2742,
      "end": 2766
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2767,
          "end": 2771
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2772,
                "end": 2776
              },
              "typeArguments": null,
              "start": 2772,
              "end": 2776
            }
          ],
          "start": 2771,
          "end": 2777
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2778,
                "end": 2782
              },
              "start": 2778,
              "end": 2783
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R4",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2787,
                  "end": 2789
                },
                "typeArguments": null,
                "start": 2787,
                "end": 2789
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 2790,
                      "end": 2796
                    },
                    "start": 2790,
                    "end": 2796
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R4",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2805,
                        "end": 2807
                      },
                      "typeArguments": null,
                      "start": 2805,
                      "end": 2807
                    },
                    "start": 2799,
                    "end": 2807
                  }
                ],
                "start": 2790,
                "end": 2807
              },
              "start": 2787,
              "end": 2808
            },
            "start": 2778,
            "end": 2808
          }
        ],
        "optional": false,
        "start": 2767,
        "end": 2809
      },
      "directive": null,
      "start": 2767,
      "end": 2810
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2811,
          "end": 2815
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2816,
                "end": 2820
              },
              "typeArguments": null,
              "start": 2816,
              "end": 2820
            }
          ],
          "start": 2815,
          "end": 2821
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2822,
                "end": 2826
              },
              "start": 2822,
              "end": 2827
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R5",
                "optional": false,
                "typeAnnotation": null,
                "start": 2831,
                "end": 2833
              },
              "typeArguments": null,
              "start": 2831,
              "end": 2833
            },
            "start": 2822,
            "end": 2833
          }
        ],
        "optional": false,
        "start": 2811,
        "end": 2834
      },
      "directive": null,
      "start": 2811,
      "end": 2835
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2836,
          "end": 2840
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2841,
                "end": 2845
              },
              "typeArguments": null,
              "start": 2841,
              "end": 2845
            }
          ],
          "start": 2840,
          "end": 2846
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2847,
                "end": 2851
              },
              "start": 2847,
              "end": 2852
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R5",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2856,
                  "end": 2858
                },
                "typeArguments": null,
                "start": 2856,
                "end": 2858
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 2859,
                      "end": 2865
                    },
                    "start": 2859,
                    "end": 2865
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R5",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2874,
                        "end": 2876
                      },
                      "typeArguments": null,
                      "start": 2874,
                      "end": 2876
                    },
                    "start": 2868,
                    "end": 2876
                  }
                ],
                "start": 2859,
                "end": 2876
              },
              "start": 2856,
              "end": 2877
            },
            "start": 2847,
            "end": 2877
          }
        ],
        "optional": false,
        "start": 2836,
        "end": 2878
      },
      "directive": null,
      "start": 2836,
      "end": 2879
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2880,
          "end": 2884
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2885,
                "end": 2889
              },
              "typeArguments": null,
              "start": 2885,
              "end": 2889
            }
          ],
          "start": 2884,
          "end": 2890
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2891,
                "end": 2895
              },
              "start": 2891,
              "end": 2896
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R6",
                "optional": false,
                "typeAnnotation": null,
                "start": 2900,
                "end": 2902
              },
              "typeArguments": null,
              "start": 2900,
              "end": 2902
            },
            "start": 2891,
            "end": 2902
          }
        ],
        "optional": false,
        "start": 2880,
        "end": 2903
      },
      "directive": null,
      "start": 2880,
      "end": 2904
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2905,
          "end": 2909
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2910,
                "end": 2914
              },
              "typeArguments": null,
              "start": 2910,
              "end": 2914
            }
          ],
          "start": 2909,
          "end": 2915
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2916,
                "end": 2920
              },
              "start": 2916,
              "end": 2921
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R6",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2925,
                  "end": 2927
                },
                "typeArguments": null,
                "start": 2925,
                "end": 2927
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 2928,
                      "end": 2934
                    },
                    "start": 2928,
                    "end": 2934
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R6",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2943,
                        "end": 2945
                      },
                      "typeArguments": null,
                      "start": 2943,
                      "end": 2945
                    },
                    "start": 2937,
                    "end": 2945
                  }
                ],
                "start": 2928,
                "end": 2945
              },
              "start": 2925,
              "end": 2946
            },
            "start": 2916,
            "end": 2946
          }
        ],
        "optional": false,
        "start": 2905,
        "end": 2947
      },
      "directive": null,
      "start": 2905,
      "end": 2948
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2949,
          "end": 2953
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2954,
                "end": 2958
              },
              "typeArguments": null,
              "start": 2954,
              "end": 2958
            }
          ],
          "start": 2953,
          "end": 2959
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2960,
                "end": 2964
              },
              "start": 2960,
              "end": 2965
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R7",
                "optional": false,
                "typeAnnotation": null,
                "start": 2969,
                "end": 2971
              },
              "typeArguments": null,
              "start": 2969,
              "end": 2971
            },
            "start": 2960,
            "end": 2971
          }
        ],
        "optional": false,
        "start": 2949,
        "end": 2972
      },
      "directive": null,
      "start": 2949,
      "end": 2973
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 2974,
          "end": 2978
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 2979,
                "end": 2983
              },
              "typeArguments": null,
              "start": 2979,
              "end": 2983
            }
          ],
          "start": 2978,
          "end": 2984
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2985,
                "end": 2989
              },
              "start": 2985,
              "end": 2990
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R7",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2994,
                  "end": 2996
                },
                "typeArguments": null,
                "start": 2994,
                "end": 2996
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 2997,
                      "end": 3003
                    },
                    "start": 2997,
                    "end": 3003
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R7",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3012,
                        "end": 3014
                      },
                      "typeArguments": null,
                      "start": 3012,
                      "end": 3014
                    },
                    "start": 3006,
                    "end": 3014
                  }
                ],
                "start": 2997,
                "end": 3014
              },
              "start": 2994,
              "end": 3015
            },
            "start": 2985,
            "end": 3015
          }
        ],
        "optional": false,
        "start": 2974,
        "end": 3016
      },
      "directive": null,
      "start": 2974,
      "end": 3017
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3018,
          "end": 3022
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3023,
                "end": 3027
              },
              "typeArguments": null,
              "start": 3023,
              "end": 3027
            }
          ],
          "start": 3022,
          "end": 3028
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3029,
                "end": 3033
              },
              "start": 3029,
              "end": 3034
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R8",
                "optional": false,
                "typeAnnotation": null,
                "start": 3038,
                "end": 3040
              },
              "typeArguments": null,
              "start": 3038,
              "end": 3040
            },
            "start": 3029,
            "end": 3040
          }
        ],
        "optional": false,
        "start": 3018,
        "end": 3041
      },
      "directive": null,
      "start": 3018,
      "end": 3042
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3043,
          "end": 3047
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3048,
                "end": 3052
              },
              "typeArguments": null,
              "start": 3048,
              "end": 3052
            }
          ],
          "start": 3047,
          "end": 3053
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3054,
                "end": 3058
              },
              "start": 3054,
              "end": 3059
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R8",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3063,
                  "end": 3065
                },
                "typeArguments": null,
                "start": 3063,
                "end": 3065
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3066,
                      "end": 3072
                    },
                    "start": 3066,
                    "end": 3072
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R8",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3081,
                        "end": 3083
                      },
                      "typeArguments": null,
                      "start": 3081,
                      "end": 3083
                    },
                    "start": 3075,
                    "end": 3083
                  }
                ],
                "start": 3066,
                "end": 3083
              },
              "start": 3063,
              "end": 3084
            },
            "start": 3054,
            "end": 3084
          }
        ],
        "optional": false,
        "start": 3043,
        "end": 3085
      },
      "directive": null,
      "start": 3043,
      "end": 3086
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3087,
          "end": 3091
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3092,
                "end": 3096
              },
              "typeArguments": null,
              "start": 3092,
              "end": 3096
            }
          ],
          "start": 3091,
          "end": 3097
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3098,
                "end": 3102
              },
              "start": 3098,
              "end": 3103
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R9",
                "optional": false,
                "typeAnnotation": null,
                "start": 3107,
                "end": 3109
              },
              "typeArguments": null,
              "start": 3107,
              "end": 3109
            },
            "start": 3098,
            "end": 3109
          }
        ],
        "optional": false,
        "start": 3087,
        "end": 3110
      },
      "directive": null,
      "start": 3087,
      "end": 3111
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3112,
          "end": 3116
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3117,
                "end": 3121
              },
              "typeArguments": null,
              "start": 3117,
              "end": 3121
            }
          ],
          "start": 3116,
          "end": 3122
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3123,
                "end": 3127
              },
              "start": 3123,
              "end": 3128
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R9",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3132,
                  "end": 3134
                },
                "typeArguments": null,
                "start": 3132,
                "end": 3134
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3135,
                      "end": 3141
                    },
                    "start": 3135,
                    "end": 3141
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R9",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3150,
                        "end": 3152
                      },
                      "typeArguments": null,
                      "start": 3150,
                      "end": 3152
                    },
                    "start": 3144,
                    "end": 3152
                  }
                ],
                "start": 3135,
                "end": 3152
              },
              "start": 3132,
              "end": 3153
            },
            "start": 3123,
            "end": 3153
          }
        ],
        "optional": false,
        "start": 3112,
        "end": 3154
      },
      "directive": null,
      "start": 3112,
      "end": 3155
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3156,
          "end": 3160
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3161,
                "end": 3165
              },
              "typeArguments": null,
              "start": 3161,
              "end": 3165
            }
          ],
          "start": 3160,
          "end": 3166
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3167,
                "end": 3171
              },
              "start": 3167,
              "end": 3172
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R10",
                "optional": false,
                "typeAnnotation": null,
                "start": 3176,
                "end": 3179
              },
              "typeArguments": null,
              "start": 3176,
              "end": 3179
            },
            "start": 3167,
            "end": 3179
          }
        ],
        "optional": false,
        "start": 3156,
        "end": 3180
      },
      "directive": null,
      "start": 3156,
      "end": 3181
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3182,
          "end": 3186
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3187,
                "end": 3191
              },
              "typeArguments": null,
              "start": 3187,
              "end": 3191
            }
          ],
          "start": 3186,
          "end": 3192
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3193,
                "end": 3197
              },
              "start": 3193,
              "end": 3198
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R10",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3202,
                  "end": 3205
                },
                "typeArguments": null,
                "start": 3202,
                "end": 3205
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3206,
                      "end": 3212
                    },
                    "start": 3206,
                    "end": 3212
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R10",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3221,
                        "end": 3224
                      },
                      "typeArguments": null,
                      "start": 3221,
                      "end": 3224
                    },
                    "start": 3215,
                    "end": 3224
                  }
                ],
                "start": 3206,
                "end": 3224
              },
              "start": 3202,
              "end": 3225
            },
            "start": 3193,
            "end": 3225
          }
        ],
        "optional": false,
        "start": 3182,
        "end": 3226
      },
      "directive": null,
      "start": 3182,
      "end": 3227
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3228,
          "end": 3232
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3233,
                "end": 3237
              },
              "typeArguments": null,
              "start": 3233,
              "end": 3237
            }
          ],
          "start": 3232,
          "end": 3238
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3239,
                "end": 3243
              },
              "start": 3239,
              "end": 3244
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R11",
                "optional": false,
                "typeAnnotation": null,
                "start": 3248,
                "end": 3251
              },
              "typeArguments": null,
              "start": 3248,
              "end": 3251
            },
            "start": 3239,
            "end": 3251
          }
        ],
        "optional": false,
        "start": 3228,
        "end": 3252
      },
      "directive": null,
      "start": 3228,
      "end": 3253
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3254,
          "end": 3258
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3259,
                "end": 3263
              },
              "typeArguments": null,
              "start": 3259,
              "end": 3263
            }
          ],
          "start": 3258,
          "end": 3264
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3265,
                "end": 3269
              },
              "start": 3265,
              "end": 3270
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R11",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3274,
                  "end": 3277
                },
                "typeArguments": null,
                "start": 3274,
                "end": 3277
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3278,
                      "end": 3284
                    },
                    "start": 3278,
                    "end": 3284
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R11",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3293,
                        "end": 3296
                      },
                      "typeArguments": null,
                      "start": 3293,
                      "end": 3296
                    },
                    "start": 3287,
                    "end": 3296
                  }
                ],
                "start": 3278,
                "end": 3296
              },
              "start": 3274,
              "end": 3297
            },
            "start": 3265,
            "end": 3297
          }
        ],
        "optional": false,
        "start": 3254,
        "end": 3298
      },
      "directive": null,
      "start": 3254,
      "end": 3299
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3300,
          "end": 3304
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3305,
                "end": 3309
              },
              "typeArguments": null,
              "start": 3305,
              "end": 3309
            }
          ],
          "start": 3304,
          "end": 3310
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3311,
                "end": 3315
              },
              "start": 3311,
              "end": 3316
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R12",
                "optional": false,
                "typeAnnotation": null,
                "start": 3320,
                "end": 3323
              },
              "typeArguments": null,
              "start": 3320,
              "end": 3323
            },
            "start": 3311,
            "end": 3323
          }
        ],
        "optional": false,
        "start": 3300,
        "end": 3324
      },
      "directive": null,
      "start": 3300,
      "end": 3325
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3326,
          "end": 3330
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3331,
                "end": 3335
              },
              "typeArguments": null,
              "start": 3331,
              "end": 3335
            }
          ],
          "start": 3330,
          "end": 3336
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3337,
                "end": 3341
              },
              "start": 3337,
              "end": 3342
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R12",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3346,
                  "end": 3349
                },
                "typeArguments": null,
                "start": 3346,
                "end": 3349
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3350,
                      "end": 3356
                    },
                    "start": 3350,
                    "end": 3356
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R12",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3365,
                        "end": 3368
                      },
                      "typeArguments": null,
                      "start": 3365,
                      "end": 3368
                    },
                    "start": 3359,
                    "end": 3368
                  }
                ],
                "start": 3350,
                "end": 3368
              },
              "start": 3346,
              "end": 3369
            },
            "start": 3337,
            "end": 3369
          }
        ],
        "optional": false,
        "start": 3326,
        "end": 3370
      },
      "directive": null,
      "start": 3326,
      "end": 3371
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3372,
          "end": 3376
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3377,
                "end": 3381
              },
              "typeArguments": null,
              "start": 3377,
              "end": 3381
            }
          ],
          "start": 3376,
          "end": 3382
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3383,
                "end": 3387
              },
              "start": 3383,
              "end": 3388
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R13",
                "optional": false,
                "typeAnnotation": null,
                "start": 3392,
                "end": 3395
              },
              "typeArguments": null,
              "start": 3392,
              "end": 3395
            },
            "start": 3383,
            "end": 3395
          }
        ],
        "optional": false,
        "start": 3372,
        "end": 3396
      },
      "directive": null,
      "start": 3372,
      "end": 3397
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3398,
          "end": 3402
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3403,
                "end": 3407
              },
              "typeArguments": null,
              "start": 3403,
              "end": 3407
            }
          ],
          "start": 3402,
          "end": 3408
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3409,
                "end": 3413
              },
              "start": 3409,
              "end": 3414
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R13",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3418,
                  "end": 3421
                },
                "typeArguments": null,
                "start": 3418,
                "end": 3421
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3422,
                      "end": 3428
                    },
                    "start": 3422,
                    "end": 3428
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R13",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3437,
                        "end": 3440
                      },
                      "typeArguments": null,
                      "start": 3437,
                      "end": 3440
                    },
                    "start": 3431,
                    "end": 3440
                  }
                ],
                "start": 3422,
                "end": 3440
              },
              "start": 3418,
              "end": 3441
            },
            "start": 3409,
            "end": 3441
          }
        ],
        "optional": false,
        "start": 3398,
        "end": 3442
      },
      "directive": null,
      "start": 3398,
      "end": 3443
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3444,
          "end": 3448
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3449,
                "end": 3453
              },
              "typeArguments": null,
              "start": 3449,
              "end": 3453
            }
          ],
          "start": 3448,
          "end": 3454
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3455,
                "end": 3459
              },
              "start": 3455,
              "end": 3460
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R14",
                "optional": false,
                "typeAnnotation": null,
                "start": 3464,
                "end": 3467
              },
              "typeArguments": null,
              "start": 3464,
              "end": 3467
            },
            "start": 3455,
            "end": 3467
          }
        ],
        "optional": false,
        "start": 3444,
        "end": 3468
      },
      "directive": null,
      "start": 3444,
      "end": 3469
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3470,
          "end": 3474
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3475,
                "end": 3479
              },
              "typeArguments": null,
              "start": 3475,
              "end": 3479
            }
          ],
          "start": 3474,
          "end": 3480
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3481,
                "end": 3485
              },
              "start": 3481,
              "end": 3486
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R14",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3490,
                  "end": 3493
                },
                "typeArguments": null,
                "start": 3490,
                "end": 3493
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3494,
                      "end": 3500
                    },
                    "start": 3494,
                    "end": 3500
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R14",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3509,
                        "end": 3512
                      },
                      "typeArguments": null,
                      "start": 3509,
                      "end": 3512
                    },
                    "start": 3503,
                    "end": 3512
                  }
                ],
                "start": 3494,
                "end": 3512
              },
              "start": 3490,
              "end": 3513
            },
            "start": 3481,
            "end": 3513
          }
        ],
        "optional": false,
        "start": 3470,
        "end": 3514
      },
      "directive": null,
      "start": 3470,
      "end": 3515
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3516,
          "end": 3520
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3521,
                "end": 3525
              },
              "typeArguments": null,
              "start": 3521,
              "end": 3525
            }
          ],
          "start": 3520,
          "end": 3526
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3527,
                "end": 3531
              },
              "start": 3527,
              "end": 3532
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R15",
                "optional": false,
                "typeAnnotation": null,
                "start": 3536,
                "end": 3539
              },
              "typeArguments": null,
              "start": 3536,
              "end": 3539
            },
            "start": 3527,
            "end": 3539
          }
        ],
        "optional": false,
        "start": 3516,
        "end": 3540
      },
      "directive": null,
      "start": 3516,
      "end": 3541
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3542,
          "end": 3546
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3547,
                "end": 3551
              },
              "typeArguments": null,
              "start": 3547,
              "end": 3551
            }
          ],
          "start": 3546,
          "end": 3552
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3553,
                "end": 3557
              },
              "start": 3553,
              "end": 3558
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R15",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3562,
                  "end": 3565
                },
                "typeArguments": null,
                "start": 3562,
                "end": 3565
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3566,
                      "end": 3572
                    },
                    "start": 3566,
                    "end": 3572
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R15",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3581,
                        "end": 3584
                      },
                      "typeArguments": null,
                      "start": 3581,
                      "end": 3584
                    },
                    "start": 3575,
                    "end": 3584
                  }
                ],
                "start": 3566,
                "end": 3584
              },
              "start": 3562,
              "end": 3585
            },
            "start": 3553,
            "end": 3585
          }
        ],
        "optional": false,
        "start": 3542,
        "end": 3586
      },
      "directive": null,
      "start": 3542,
      "end": 3587
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3588,
          "end": 3592
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3593,
                "end": 3597
              },
              "typeArguments": null,
              "start": 3593,
              "end": 3597
            }
          ],
          "start": 3592,
          "end": 3598
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3599,
                "end": 3603
              },
              "start": 3599,
              "end": 3604
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R16",
                "optional": false,
                "typeAnnotation": null,
                "start": 3608,
                "end": 3611
              },
              "typeArguments": null,
              "start": 3608,
              "end": 3611
            },
            "start": 3599,
            "end": 3611
          }
        ],
        "optional": false,
        "start": 3588,
        "end": 3612
      },
      "directive": null,
      "start": 3588,
      "end": 3613
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3614,
          "end": 3618
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3619,
                "end": 3623
              },
              "typeArguments": null,
              "start": 3619,
              "end": 3623
            }
          ],
          "start": 3618,
          "end": 3624
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3625,
                "end": 3629
              },
              "start": 3625,
              "end": 3630
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R16",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3634,
                  "end": 3637
                },
                "typeArguments": null,
                "start": 3634,
                "end": 3637
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3638,
                      "end": 3644
                    },
                    "start": 3638,
                    "end": 3644
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R16",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3653,
                        "end": 3656
                      },
                      "typeArguments": null,
                      "start": 3653,
                      "end": 3656
                    },
                    "start": 3647,
                    "end": 3656
                  }
                ],
                "start": 3638,
                "end": 3656
              },
              "start": 3634,
              "end": 3657
            },
            "start": 3625,
            "end": 3657
          }
        ],
        "optional": false,
        "start": 3614,
        "end": 3658
      },
      "directive": null,
      "start": 3614,
      "end": 3659
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3660,
          "end": 3664
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3665,
                "end": 3669
              },
              "typeArguments": null,
              "start": 3665,
              "end": 3669
            }
          ],
          "start": 3664,
          "end": 3670
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3671,
                "end": 3675
              },
              "start": 3671,
              "end": 3676
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R17",
                "optional": false,
                "typeAnnotation": null,
                "start": 3680,
                "end": 3683
              },
              "typeArguments": null,
              "start": 3680,
              "end": 3683
            },
            "start": 3671,
            "end": 3683
          }
        ],
        "optional": false,
        "start": 3660,
        "end": 3684
      },
      "directive": null,
      "start": 3660,
      "end": 3685
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3686,
          "end": 3690
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3691,
                "end": 3695
              },
              "typeArguments": null,
              "start": 3691,
              "end": 3695
            }
          ],
          "start": 3690,
          "end": 3696
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3697,
                "end": 3701
              },
              "start": 3697,
              "end": 3702
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R17",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3706,
                  "end": 3709
                },
                "typeArguments": null,
                "start": 3706,
                "end": 3709
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3710,
                      "end": 3716
                    },
                    "start": 3710,
                    "end": 3716
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R17",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3725,
                        "end": 3728
                      },
                      "typeArguments": null,
                      "start": 3725,
                      "end": 3728
                    },
                    "start": 3719,
                    "end": 3728
                  }
                ],
                "start": 3710,
                "end": 3728
              },
              "start": 3706,
              "end": 3729
            },
            "start": 3697,
            "end": 3729
          }
        ],
        "optional": false,
        "start": 3686,
        "end": 3730
      },
      "directive": null,
      "start": 3686,
      "end": 3731
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3732,
          "end": 3736
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3737,
                "end": 3741
              },
              "typeArguments": null,
              "start": 3737,
              "end": 3741
            }
          ],
          "start": 3736,
          "end": 3742
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3743,
                "end": 3747
              },
              "start": 3743,
              "end": 3748
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R18",
                "optional": false,
                "typeAnnotation": null,
                "start": 3752,
                "end": 3755
              },
              "typeArguments": null,
              "start": 3752,
              "end": 3755
            },
            "start": 3743,
            "end": 3755
          }
        ],
        "optional": false,
        "start": 3732,
        "end": 3756
      },
      "directive": null,
      "start": 3732,
      "end": 3757
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3758,
          "end": 3762
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3763,
                "end": 3767
              },
              "typeArguments": null,
              "start": 3763,
              "end": 3767
            }
          ],
          "start": 3762,
          "end": 3768
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3769,
                "end": 3773
              },
              "start": 3769,
              "end": 3774
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R18",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3778,
                  "end": 3781
                },
                "typeArguments": null,
                "start": 3778,
                "end": 3781
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3782,
                      "end": 3788
                    },
                    "start": 3782,
                    "end": 3788
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R18",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3797,
                        "end": 3800
                      },
                      "typeArguments": null,
                      "start": 3797,
                      "end": 3800
                    },
                    "start": 3791,
                    "end": 3800
                  }
                ],
                "start": 3782,
                "end": 3800
              },
              "start": 3778,
              "end": 3801
            },
            "start": 3769,
            "end": 3801
          }
        ],
        "optional": false,
        "start": 3758,
        "end": 3802
      },
      "directive": null,
      "start": 3758,
      "end": 3803
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3804,
          "end": 3808
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3809,
                "end": 3813
              },
              "typeArguments": null,
              "start": 3809,
              "end": 3813
            }
          ],
          "start": 3808,
          "end": 3814
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3815,
                "end": 3819
              },
              "start": 3815,
              "end": 3820
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R19",
                "optional": false,
                "typeAnnotation": null,
                "start": 3824,
                "end": 3827
              },
              "typeArguments": null,
              "start": 3824,
              "end": 3827
            },
            "start": 3815,
            "end": 3827
          }
        ],
        "optional": false,
        "start": 3804,
        "end": 3828
      },
      "directive": null,
      "start": 3804,
      "end": 3829
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3830,
          "end": 3834
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3835,
                "end": 3839
              },
              "typeArguments": null,
              "start": 3835,
              "end": 3839
            }
          ],
          "start": 3834,
          "end": 3840
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3841,
                "end": 3845
              },
              "start": 3841,
              "end": 3846
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R19",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3850,
                  "end": 3853
                },
                "typeArguments": null,
                "start": 3850,
                "end": 3853
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3854,
                      "end": 3860
                    },
                    "start": 3854,
                    "end": 3860
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R19",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3869,
                        "end": 3872
                      },
                      "typeArguments": null,
                      "start": 3869,
                      "end": 3872
                    },
                    "start": 3863,
                    "end": 3872
                  }
                ],
                "start": 3854,
                "end": 3872
              },
              "start": 3850,
              "end": 3873
            },
            "start": 3841,
            "end": 3873
          }
        ],
        "optional": false,
        "start": 3830,
        "end": 3874
      },
      "directive": null,
      "start": 3830,
      "end": 3875
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3876,
          "end": 3880
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3881,
                "end": 3885
              },
              "typeArguments": null,
              "start": 3881,
              "end": 3885
            }
          ],
          "start": 3880,
          "end": 3886
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3887,
                "end": 3891
              },
              "start": 3887,
              "end": 3892
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R20",
                "optional": false,
                "typeAnnotation": null,
                "start": 3896,
                "end": 3899
              },
              "typeArguments": null,
              "start": 3896,
              "end": 3899
            },
            "start": 3887,
            "end": 3899
          }
        ],
        "optional": false,
        "start": 3876,
        "end": 3900
      },
      "directive": null,
      "start": 3876,
      "end": 3901
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3902,
          "end": 3906
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3907,
                "end": 3911
              },
              "typeArguments": null,
              "start": 3907,
              "end": 3911
            }
          ],
          "start": 3906,
          "end": 3912
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3913,
                "end": 3917
              },
              "start": 3913,
              "end": 3918
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R20",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3922,
                  "end": 3925
                },
                "typeArguments": null,
                "start": 3922,
                "end": 3925
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3926,
                      "end": 3932
                    },
                    "start": 3926,
                    "end": 3932
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R20",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3941,
                        "end": 3944
                      },
                      "typeArguments": null,
                      "start": 3941,
                      "end": 3944
                    },
                    "start": 3935,
                    "end": 3944
                  }
                ],
                "start": 3926,
                "end": 3944
              },
              "start": 3922,
              "end": 3945
            },
            "start": 3913,
            "end": 3945
          }
        ],
        "optional": false,
        "start": 3902,
        "end": 3946
      },
      "directive": null,
      "start": 3902,
      "end": 3947
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3948,
          "end": 3952
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3953,
                "end": 3957
              },
              "typeArguments": null,
              "start": 3953,
              "end": 3957
            }
          ],
          "start": 3952,
          "end": 3958
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3959,
                "end": 3963
              },
              "start": 3959,
              "end": 3964
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R21",
                "optional": false,
                "typeAnnotation": null,
                "start": 3968,
                "end": 3971
              },
              "typeArguments": null,
              "start": 3968,
              "end": 3971
            },
            "start": 3959,
            "end": 3971
          }
        ],
        "optional": false,
        "start": 3948,
        "end": 3972
      },
      "directive": null,
      "start": 3948,
      "end": 3973
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 3974,
          "end": 3978
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 3979,
                "end": 3983
              },
              "typeArguments": null,
              "start": 3979,
              "end": 3983
            }
          ],
          "start": 3978,
          "end": 3984
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 3985,
                "end": 3989
              },
              "start": 3985,
              "end": 3990
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R21",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3994,
                  "end": 3997
                },
                "typeArguments": null,
                "start": 3994,
                "end": 3997
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 3998,
                      "end": 4004
                    },
                    "start": 3998,
                    "end": 4004
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R21",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4013,
                        "end": 4016
                      },
                      "typeArguments": null,
                      "start": 4013,
                      "end": 4016
                    },
                    "start": 4007,
                    "end": 4016
                  }
                ],
                "start": 3998,
                "end": 4016
              },
              "start": 3994,
              "end": 4017
            },
            "start": 3985,
            "end": 4017
          }
        ],
        "optional": false,
        "start": 3974,
        "end": 4018
      },
      "directive": null,
      "start": 3974,
      "end": 4019
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4020,
          "end": 4024
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4025,
                "end": 4029
              },
              "typeArguments": null,
              "start": 4025,
              "end": 4029
            }
          ],
          "start": 4024,
          "end": 4030
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4031,
                "end": 4035
              },
              "start": 4031,
              "end": 4036
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R22",
                "optional": false,
                "typeAnnotation": null,
                "start": 4040,
                "end": 4043
              },
              "typeArguments": null,
              "start": 4040,
              "end": 4043
            },
            "start": 4031,
            "end": 4043
          }
        ],
        "optional": false,
        "start": 4020,
        "end": 4044
      },
      "directive": null,
      "start": 4020,
      "end": 4045
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4046,
          "end": 4050
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4051,
                "end": 4055
              },
              "typeArguments": null,
              "start": 4051,
              "end": 4055
            }
          ],
          "start": 4050,
          "end": 4056
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4057,
                "end": 4061
              },
              "start": 4057,
              "end": 4062
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R23",
                "optional": false,
                "typeAnnotation": null,
                "start": 4066,
                "end": 4069
              },
              "typeArguments": null,
              "start": 4066,
              "end": 4069
            },
            "start": 4057,
            "end": 4069
          }
        ],
        "optional": false,
        "start": 4046,
        "end": 4070
      },
      "directive": null,
      "start": 4046,
      "end": 4071
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4072,
          "end": 4076
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4077,
                "end": 4081
              },
              "typeArguments": null,
              "start": 4077,
              "end": 4081
            }
          ],
          "start": 4076,
          "end": 4082
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4083,
                "end": 4087
              },
              "start": 4083,
              "end": 4088
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R23",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4092,
                  "end": 4095
                },
                "typeArguments": null,
                "start": 4092,
                "end": 4095
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4096,
                      "end": 4102
                    },
                    "start": 4096,
                    "end": 4102
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R23",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4111,
                        "end": 4114
                      },
                      "typeArguments": null,
                      "start": 4111,
                      "end": 4114
                    },
                    "start": 4105,
                    "end": 4114
                  }
                ],
                "start": 4096,
                "end": 4114
              },
              "start": 4092,
              "end": 4115
            },
            "start": 4083,
            "end": 4115
          }
        ],
        "optional": false,
        "start": 4072,
        "end": 4116
      },
      "directive": null,
      "start": 4072,
      "end": 4117
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4118,
          "end": 4122
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4123,
                "end": 4127
              },
              "typeArguments": null,
              "start": 4123,
              "end": 4127
            }
          ],
          "start": 4122,
          "end": 4128
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4129,
                "end": 4133
              },
              "start": 4129,
              "end": 4134
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R24",
                "optional": false,
                "typeAnnotation": null,
                "start": 4138,
                "end": 4141
              },
              "typeArguments": null,
              "start": 4138,
              "end": 4141
            },
            "start": 4129,
            "end": 4141
          }
        ],
        "optional": false,
        "start": 4118,
        "end": 4142
      },
      "directive": null,
      "start": 4118,
      "end": 4143
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4144,
          "end": 4148
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4149,
                "end": 4153
              },
              "typeArguments": null,
              "start": 4149,
              "end": 4153
            }
          ],
          "start": 4148,
          "end": 4154
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4155,
                "end": 4159
              },
              "start": 4155,
              "end": 4160
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R24",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4164,
                  "end": 4167
                },
                "typeArguments": null,
                "start": 4164,
                "end": 4167
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4168,
                      "end": 4174
                    },
                    "start": 4168,
                    "end": 4174
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R24",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4183,
                        "end": 4186
                      },
                      "typeArguments": null,
                      "start": 4183,
                      "end": 4186
                    },
                    "start": 4177,
                    "end": 4186
                  }
                ],
                "start": 4168,
                "end": 4186
              },
              "start": 4164,
              "end": 4187
            },
            "start": 4155,
            "end": 4187
          }
        ],
        "optional": false,
        "start": 4144,
        "end": 4188
      },
      "directive": null,
      "start": 4144,
      "end": 4189
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4190,
          "end": 4194
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4195,
                "end": 4199
              },
              "typeArguments": null,
              "start": 4195,
              "end": 4199
            }
          ],
          "start": 4194,
          "end": 4200
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4201,
                "end": 4205
              },
              "start": 4201,
              "end": 4206
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R25",
                "optional": false,
                "typeAnnotation": null,
                "start": 4210,
                "end": 4213
              },
              "typeArguments": null,
              "start": 4210,
              "end": 4213
            },
            "start": 4201,
            "end": 4213
          }
        ],
        "optional": false,
        "start": 4190,
        "end": 4214
      },
      "directive": null,
      "start": 4190,
      "end": 4215
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4216,
          "end": 4220
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4221,
                "end": 4225
              },
              "typeArguments": null,
              "start": 4221,
              "end": 4225
            }
          ],
          "start": 4220,
          "end": 4226
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4227,
                "end": 4231
              },
              "start": 4227,
              "end": 4232
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R25",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4236,
                  "end": 4239
                },
                "typeArguments": null,
                "start": 4236,
                "end": 4239
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4240,
                      "end": 4246
                    },
                    "start": 4240,
                    "end": 4246
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R25",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4255,
                        "end": 4258
                      },
                      "typeArguments": null,
                      "start": 4255,
                      "end": 4258
                    },
                    "start": 4249,
                    "end": 4258
                  }
                ],
                "start": 4240,
                "end": 4258
              },
              "start": 4236,
              "end": 4259
            },
            "start": 4227,
            "end": 4259
          }
        ],
        "optional": false,
        "start": 4216,
        "end": 4260
      },
      "directive": null,
      "start": 4216,
      "end": 4261
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4262,
          "end": 4266
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4267,
                "end": 4271
              },
              "typeArguments": null,
              "start": 4267,
              "end": 4271
            }
          ],
          "start": 4266,
          "end": 4272
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4273,
                "end": 4277
              },
              "start": 4273,
              "end": 4278
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R26",
                "optional": false,
                "typeAnnotation": null,
                "start": 4282,
                "end": 4285
              },
              "typeArguments": null,
              "start": 4282,
              "end": 4285
            },
            "start": 4273,
            "end": 4285
          }
        ],
        "optional": false,
        "start": 4262,
        "end": 4286
      },
      "directive": null,
      "start": 4262,
      "end": 4287
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4288,
          "end": 4292
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4293,
                "end": 4297
              },
              "typeArguments": null,
              "start": 4293,
              "end": 4297
            }
          ],
          "start": 4292,
          "end": 4298
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4299,
                "end": 4303
              },
              "start": 4299,
              "end": 4304
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R26",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4308,
                  "end": 4311
                },
                "typeArguments": null,
                "start": 4308,
                "end": 4311
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4312,
                      "end": 4318
                    },
                    "start": 4312,
                    "end": 4318
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R26",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4327,
                        "end": 4330
                      },
                      "typeArguments": null,
                      "start": 4327,
                      "end": 4330
                    },
                    "start": 4321,
                    "end": 4330
                  }
                ],
                "start": 4312,
                "end": 4330
              },
              "start": 4308,
              "end": 4331
            },
            "start": 4299,
            "end": 4331
          }
        ],
        "optional": false,
        "start": 4288,
        "end": 4332
      },
      "directive": null,
      "start": 4288,
      "end": 4333
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4334,
          "end": 4338
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4339,
                "end": 4343
              },
              "typeArguments": null,
              "start": 4339,
              "end": 4343
            }
          ],
          "start": 4338,
          "end": 4344
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4345,
                "end": 4349
              },
              "start": 4345,
              "end": 4350
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R27",
                "optional": false,
                "typeAnnotation": null,
                "start": 4354,
                "end": 4357
              },
              "typeArguments": null,
              "start": 4354,
              "end": 4357
            },
            "start": 4345,
            "end": 4357
          }
        ],
        "optional": false,
        "start": 4334,
        "end": 4358
      },
      "directive": null,
      "start": 4334,
      "end": 4359
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4360,
          "end": 4364
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4365,
                "end": 4369
              },
              "typeArguments": null,
              "start": 4365,
              "end": 4369
            }
          ],
          "start": 4364,
          "end": 4370
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4371,
                "end": 4375
              },
              "start": 4371,
              "end": 4376
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R27",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4380,
                  "end": 4383
                },
                "typeArguments": null,
                "start": 4380,
                "end": 4383
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4384,
                      "end": 4390
                    },
                    "start": 4384,
                    "end": 4390
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R27",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4399,
                        "end": 4402
                      },
                      "typeArguments": null,
                      "start": 4399,
                      "end": 4402
                    },
                    "start": 4393,
                    "end": 4402
                  }
                ],
                "start": 4384,
                "end": 4402
              },
              "start": 4380,
              "end": 4403
            },
            "start": 4371,
            "end": 4403
          }
        ],
        "optional": false,
        "start": 4360,
        "end": 4404
      },
      "directive": null,
      "start": 4360,
      "end": 4405
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4406,
          "end": 4410
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4411,
                "end": 4415
              },
              "typeArguments": null,
              "start": 4411,
              "end": 4415
            }
          ],
          "start": 4410,
          "end": 4416
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4417,
                "end": 4421
              },
              "start": 4417,
              "end": 4422
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R28",
                "optional": false,
                "typeAnnotation": null,
                "start": 4426,
                "end": 4429
              },
              "typeArguments": null,
              "start": 4426,
              "end": 4429
            },
            "start": 4417,
            "end": 4429
          }
        ],
        "optional": false,
        "start": 4406,
        "end": 4430
      },
      "directive": null,
      "start": 4406,
      "end": 4431
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4432,
          "end": 4436
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4437,
                "end": 4441
              },
              "typeArguments": null,
              "start": 4437,
              "end": 4441
            }
          ],
          "start": 4436,
          "end": 4442
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4443,
                "end": 4447
              },
              "start": 4443,
              "end": 4448
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R28",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4452,
                  "end": 4455
                },
                "typeArguments": null,
                "start": 4452,
                "end": 4455
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4456,
                      "end": 4462
                    },
                    "start": 4456,
                    "end": 4462
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R28",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4471,
                        "end": 4474
                      },
                      "typeArguments": null,
                      "start": 4471,
                      "end": 4474
                    },
                    "start": 4465,
                    "end": 4474
                  }
                ],
                "start": 4456,
                "end": 4474
              },
              "start": 4452,
              "end": 4475
            },
            "start": 4443,
            "end": 4475
          }
        ],
        "optional": false,
        "start": 4432,
        "end": 4476
      },
      "directive": null,
      "start": 4432,
      "end": 4477
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4478,
          "end": 4482
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4483,
                "end": 4487
              },
              "typeArguments": null,
              "start": 4483,
              "end": 4487
            }
          ],
          "start": 4482,
          "end": 4488
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4489,
                "end": 4493
              },
              "start": 4489,
              "end": 4494
            },
            "typeAnnotation": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "R29",
                "optional": false,
                "typeAnnotation": null,
                "start": 4498,
                "end": 4501
              },
              "typeArguments": null,
              "start": 4498,
              "end": 4501
            },
            "start": 4489,
            "end": 4501
          }
        ],
        "optional": false,
        "start": 4478,
        "end": 4502
      },
      "directive": null,
      "start": 4478,
      "end": 4503
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4504,
          "end": 4508
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4509,
                "end": 4513
              },
              "typeArguments": null,
              "start": 4509,
              "end": 4513
            }
          ],
          "start": 4508,
          "end": 4514
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4515,
                "end": 4519
              },
              "start": 4515,
              "end": 4520
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "R29",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4524,
                  "end": 4527
                },
                "typeArguments": null,
                "start": 4524,
                "end": 4527
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4528,
                      "end": 4534
                    },
                    "start": 4528,
                    "end": 4534
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "R29",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 4543,
                        "end": 4546
                      },
                      "typeArguments": null,
                      "start": 4543,
                      "end": 4546
                    },
                    "start": 4537,
                    "end": 4546
                  }
                ],
                "start": 4528,
                "end": 4546
              },
              "start": 4524,
              "end": 4547
            },
            "start": 4515,
            "end": 4547
          }
        ],
        "optional": false,
        "start": 4504,
        "end": 4548
      },
      "directive": null,
      "start": 4504,
      "end": 4549
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4550,
          "end": 4554
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4555,
                "end": 4559
              },
              "typeArguments": null,
              "start": 4555,
              "end": 4559
            }
          ],
          "start": 4554,
          "end": 4560
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4561,
                "end": 4565
              },
              "start": 4561,
              "end": 4566
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ByKind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4570,
                  "end": 4576
                },
                "typeArguments": null,
                "start": 4570,
                "end": 4576
              },
              "indexType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "a",
                  "raw": "'a'",
                  "start": 4577,
                  "end": 4580
                },
                "start": 4577,
                "end": 4580
              },
              "start": 4570,
              "end": 4581
            },
            "start": 4561,
            "end": 4581
          }
        ],
        "optional": false,
        "start": 4550,
        "end": 4582
      },
      "directive": null,
      "start": 4550,
      "end": 4583
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4584,
          "end": 4588
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4589,
                "end": 4593
              },
              "typeArguments": null,
              "start": 4589,
              "end": 4593
            }
          ],
          "start": 4588,
          "end": 4594
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4595,
                "end": 4599
              },
              "start": 4595,
              "end": 4600
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSIndexedAccessType",
                "objectType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ByKind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 4604,
                    "end": 4610
                  },
                  "typeArguments": null,
                  "start": 4604,
                  "end": 4610
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "a",
                    "raw": "'a'",
                    "start": 4611,
                    "end": 4614
                  },
                  "start": 4611,
                  "end": 4614
                },
                "start": 4604,
                "end": 4615
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4616,
                      "end": 4622
                    },
                    "start": 4616,
                    "end": 4622
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSIndexedAccessType",
                      "objectType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "ByKind",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 4631,
                          "end": 4637
                        },
                        "typeArguments": null,
                        "start": 4631,
                        "end": 4637
                      },
                      "indexType": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "a",
                          "raw": "'a'",
                          "start": 4638,
                          "end": 4641
                        },
                        "start": 4638,
                        "end": 4641
                      },
                      "start": 4631,
                      "end": 4642
                    },
                    "start": 4625,
                    "end": 4642
                  }
                ],
                "start": 4616,
                "end": 4642
              },
              "start": 4604,
              "end": 4643
            },
            "start": 4595,
            "end": 4643
          }
        ],
        "optional": false,
        "start": 4584,
        "end": 4644
      },
      "directive": null,
      "start": 4584,
      "end": 4645
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4646,
          "end": 4650
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4651,
                "end": 4655
              },
              "typeArguments": null,
              "start": 4651,
              "end": 4655
            }
          ],
          "start": 4650,
          "end": 4656
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4657,
                "end": 4661
              },
              "start": 4657,
              "end": 4662
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ByKind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4666,
                  "end": 4672
                },
                "typeArguments": null,
                "start": 4666,
                "end": 4672
              },
              "indexType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "x",
                  "raw": "'x'",
                  "start": 4673,
                  "end": 4676
                },
                "start": 4673,
                "end": 4676
              },
              "start": 4666,
              "end": 4677
            },
            "start": 4657,
            "end": 4677
          }
        ],
        "optional": false,
        "start": 4646,
        "end": 4678
      },
      "directive": null,
      "start": 4646,
      "end": 4679
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4680,
          "end": 4684
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4685,
                "end": 4689
              },
              "typeArguments": null,
              "start": 4685,
              "end": 4689
            }
          ],
          "start": 4684,
          "end": 4690
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4691,
                "end": 4695
              },
              "start": 4691,
              "end": 4696
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSIndexedAccessType",
                "objectType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ByKind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 4700,
                    "end": 4706
                  },
                  "typeArguments": null,
                  "start": 4700,
                  "end": 4706
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "x",
                    "raw": "'x'",
                    "start": 4707,
                    "end": 4710
                  },
                  "start": 4707,
                  "end": 4710
                },
                "start": 4700,
                "end": 4711
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4712,
                      "end": 4718
                    },
                    "start": 4712,
                    "end": 4718
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSIndexedAccessType",
                      "objectType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "ByKind",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 4727,
                          "end": 4733
                        },
                        "typeArguments": null,
                        "start": 4727,
                        "end": 4733
                      },
                      "indexType": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "'x'",
                          "start": 4734,
                          "end": 4737
                        },
                        "start": 4734,
                        "end": 4737
                      },
                      "start": 4727,
                      "end": 4738
                    },
                    "start": 4721,
                    "end": 4738
                  }
                ],
                "start": 4712,
                "end": 4738
              },
              "start": 4700,
              "end": 4739
            },
            "start": 4691,
            "end": 4739
          }
        ],
        "optional": false,
        "start": 4680,
        "end": 4740
      },
      "directive": null,
      "start": 4680,
      "end": 4741
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4742,
          "end": 4746
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4747,
                "end": 4751
              },
              "typeArguments": null,
              "start": 4747,
              "end": 4751
            }
          ],
          "start": 4746,
          "end": 4752
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4753,
                "end": 4757
              },
              "start": 4753,
              "end": 4758
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ByKind",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 4762,
                  "end": 4768
                },
                "typeArguments": null,
                "start": 4762,
                "end": 4768
              },
              "indexType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "opt",
                  "raw": "'opt'",
                  "start": 4769,
                  "end": 4774
                },
                "start": 4769,
                "end": 4774
              },
              "start": 4762,
              "end": 4775
            },
            "start": 4753,
            "end": 4775
          }
        ],
        "optional": false,
        "start": 4742,
        "end": 4776
      },
      "directive": null,
      "start": 4742,
      "end": 4777
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "Identifier",
          "decorators": [],
          "name": "show",
          "optional": false,
          "typeAnnotation": null,
          "start": 4778,
          "end": 4782
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Nope",
                "optional": false,
                "typeAnnotation": null,
                "start": 4783,
                "end": 4787
              },
              "typeArguments": null,
              "start": 4783,
              "end": 4787
            }
          ],
          "start": 4782,
          "end": 4788
        },
        "arguments": [
          {
            "type": "TSAsExpression",
            "expression": {
              "type": "TSNonNullExpression",
              "expression": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 4789,
                "end": 4793
              },
              "start": 4789,
              "end": 4794
            },
            "typeAnnotation": {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSIndexedAccessType",
                "objectType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ByKind",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 4798,
                    "end": 4804
                  },
                  "typeArguments": null,
                  "start": 4798,
                  "end": 4804
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "opt",
                    "raw": "'opt'",
                    "start": 4805,
                    "end": 4810
                  },
                  "start": 4805,
                  "end": 4810
                },
                "start": 4798,
                "end": 4811
              },
              "indexType": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "kind",
                      "raw": "'kind'",
                      "start": 4812,
                      "end": 4818
                    },
                    "start": 4812,
                    "end": 4818
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSIndexedAccessType",
                      "objectType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "ByKind",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 4827,
                          "end": 4833
                        },
                        "typeArguments": null,
                        "start": 4827,
                        "end": 4833
                      },
                      "indexType": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "opt",
                          "raw": "'opt'",
                          "start": 4834,
                          "end": 4839
                        },
                        "start": 4834,
                        "end": 4839
                      },
                      "start": 4827,
                      "end": 4840
                    },
                    "start": 4821,
                    "end": 4840
                  }
                ],
                "start": 4812,
                "end": 4840
              },
              "start": 4798,
              "end": 4841
            },
            "start": 4789,
            "end": 4841
          }
        ],
        "optional": false,
        "start": 4778,
        "end": 4842
      },
      "directive": null,
      "start": 4778,
      "end": 4843
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 4843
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
    "value": "NumE",
    "start": 5,
    "end": 9
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 10,
    "end": 11
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 12,
    "end": 13
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 14,
    "end": 15
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 16,
    "end": 17
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 17,
    "end": 18
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 19,
    "end": 20
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 21,
    "end": 22
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 23,
    "end": 24
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 25,
    "end": 26
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 27,
    "end": 31
  },
  {
    "type": "Identifier",
    "value": "StrE",
    "start": 32,
    "end": 36
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 37,
    "end": 38
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 39,
    "end": 40
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 41,
    "end": 42
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 43,
    "end": 46
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 46,
    "end": 47
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 48,
    "end": 49
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 50,
    "end": 51
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 52,
    "end": 55
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 56,
    "end": 57
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 58,
    "end": 65
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 66,
    "end": 71
  },
  {
    "type": "Identifier",
    "value": "sym1",
    "start": 72,
    "end": 76
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 76,
    "end": 77
  },
  {
    "type": "Identifier",
    "value": "unique",
    "start": 78,
    "end": 84
  },
  {
    "type": "Identifier",
    "value": "symbol",
    "start": 85,
    "end": 91
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 91,
    "end": 92
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 93,
    "end": 100
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 101,
    "end": 106
  },
  {
    "type": "Identifier",
    "value": "sym2",
    "start": 107,
    "end": 111
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 111,
    "end": 112
  },
  {
    "type": "Identifier",
    "value": "unique",
    "start": 113,
    "end": 119
  },
  {
    "type": "Identifier",
    "value": "symbol",
    "start": 120,
    "end": 126
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 126,
    "end": 127
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 129,
    "end": 133
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 134,
    "end": 136
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 137,
    "end": 138
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 141,
    "end": 142
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 143,
    "end": 144
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 145,
    "end": 149
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 149,
    "end": 150
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 151,
    "end": 152
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 152,
    "end": 153
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 154,
    "end": 155
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 155,
    "end": 156
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 157,
    "end": 163
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 164,
    "end": 165
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 168,
    "end": 169
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 170,
    "end": 171
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 172,
    "end": 176
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 176,
    "end": 177
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 178,
    "end": 179
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 179,
    "end": 180
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 181,
    "end": 182
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 182,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 184,
    "end": 190
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 191,
    "end": 192
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 195,
    "end": 196
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 197,
    "end": 198
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 199,
    "end": 203
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 203,
    "end": 204
  },
  {
    "type": "Identifier",
    "value": "NumE",
    "start": 205,
    "end": 209
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 209,
    "end": 210
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 210,
    "end": 211
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 211,
    "end": 212
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 213,
    "end": 214
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 214,
    "end": 215
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 216,
    "end": 222
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 223,
    "end": 224
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 227,
    "end": 228
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 229,
    "end": 230
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 231,
    "end": 235
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 235,
    "end": 236
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 237,
    "end": 240
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 240,
    "end": 241
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 242,
    "end": 243
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 243,
    "end": 244
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 245,
    "end": 251
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 252,
    "end": 253
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 256,
    "end": 257
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 258,
    "end": 259
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 260,
    "end": 264
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 264,
    "end": 265
  },
  {
    "type": "Identifier",
    "value": "StrE",
    "start": 266,
    "end": 270
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 270,
    "end": 271
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 271,
    "end": 272
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 272,
    "end": 273
  },
  {
    "type": "Identifier",
    "value": "e",
    "start": 274,
    "end": 275
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 275,
    "end": 276
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 277,
    "end": 283
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 284,
    "end": 285
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 288,
    "end": 289
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 290,
    "end": 291
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 292,
    "end": 296
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 296,
    "end": 297
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 298,
    "end": 304
  },
  {
    "type": "Identifier",
    "value": "sym1",
    "start": 305,
    "end": 309
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 309,
    "end": 310
  },
  {
    "type": "Identifier",
    "value": "f",
    "start": 311,
    "end": 312
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 312,
    "end": 313
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 314,
    "end": 320
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 321,
    "end": 322
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 325,
    "end": 326
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 327,
    "end": 328
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 329,
    "end": 333
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 333,
    "end": 334
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 335,
    "end": 339
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 339,
    "end": 340
  },
  {
    "type": "Identifier",
    "value": "g",
    "start": 341,
    "end": 342
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 342,
    "end": 343
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 344,
    "end": 350
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 351,
    "end": 352
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 355,
    "end": 356
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 357,
    "end": 358
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 359,
    "end": 363
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 363,
    "end": 364
  },
  {
    "type": "Null",
    "value": "null",
    "start": 365,
    "end": 369
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 369,
    "end": 370
  },
  {
    "type": "Identifier",
    "value": "h",
    "start": 371,
    "end": 372
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 372,
    "end": 373
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 374,
    "end": 380
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 381,
    "end": 382
  },
  {
    "type": "Punctuator",
    "value": "|",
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
    "type": "Identifier",
    "value": "kind",
    "start": 389,
    "end": 393
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 393,
    "end": 394
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 395,
    "end": 404
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 404,
    "end": 405
  },
  {
    "type": "Identifier",
    "value": "i",
    "start": 406,
    "end": 407
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 407,
    "end": 408
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 409,
    "end": 415
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 416,
    "end": 417
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 420,
    "end": 421
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 422,
    "end": 423
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 424,
    "end": 428
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 428,
    "end": 429
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 430,
    "end": 435
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 435,
    "end": 436
  },
  {
    "type": "Identifier",
    "value": "j",
    "start": 437,
    "end": 438
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 438,
    "end": 439
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 440,
    "end": 446
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 447,
    "end": 448
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 451,
    "end": 452
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 453,
    "end": 454
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 455,
    "end": 459
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 459,
    "end": 460
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 460,
    "end": 461
  },
  {
    "type": "String",
    "value": "'opt'",
    "start": 462,
    "end": 467
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 467,
    "end": 468
  },
  {
    "type": "Identifier",
    "value": "k",
    "start": 469,
    "end": 470
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 470,
    "end": 471
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 472,
    "end": 478
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 479,
    "end": 480
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 483,
    "end": 484
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 485,
    "end": 486
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 486,
    "end": 487
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 488,
    "end": 492
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 492,
    "end": 493
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 494,
    "end": 497
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 498,
    "end": 499
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 500,
    "end": 501
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 502,
    "end": 503
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 504,
    "end": 505
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 505,
    "end": 506
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 507,
    "end": 513
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 514,
    "end": 515
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 515,
    "end": 516
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 519,
    "end": 520
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 521,
    "end": 522
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 522,
    "end": 523
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 524,
    "end": 528
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 528,
    "end": 529
  },
  {
    "type": "String",
    "value": "'y'",
    "start": 530,
    "end": 533
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 534,
    "end": 535
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 536,
    "end": 537
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 538,
    "end": 539
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 540,
    "end": 544
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 544,
    "end": 545
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 546,
    "end": 552
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 552,
    "end": 553
  },
  {
    "type": "Identifier",
    "value": "m",
    "start": 554,
    "end": 555
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 555,
    "end": 556
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 557,
    "end": 563
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 564,
    "end": 565
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 565,
    "end": 566
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 569,
    "end": 570
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 571,
    "end": 572
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 572,
    "end": 578
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 579,
    "end": 580
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 581,
    "end": 582
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 583,
    "end": 587
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 587,
    "end": 588
  },
  {
    "type": "String",
    "value": "'branded'",
    "start": 589,
    "end": 598
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 599,
    "end": 600
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 600,
    "end": 601
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 601,
    "end": 602
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 604,
    "end": 608
  },
  {
    "type": "Identifier",
    "value": "R1",
    "start": 609,
    "end": 611
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 612,
    "end": 613
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 614,
    "end": 621
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 621,
    "end": 622
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 622,
    "end": 624
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 624,
    "end": 625
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 626,
    "end": 627
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 628,
    "end": 632
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 632,
    "end": 633
  },
  {
    "type": "Identifier",
    "value": "NumE",
    "start": 634,
    "end": 638
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 638,
    "end": 639
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 639,
    "end": 640
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 641,
    "end": 642
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 642,
    "end": 643
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 643,
    "end": 644
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 645,
    "end": 649
  },
  {
    "type": "Identifier",
    "value": "R2",
    "start": 650,
    "end": 652
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 653,
    "end": 654
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 655,
    "end": 662
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 662,
    "end": 663
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 663,
    "end": 665
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 665,
    "end": 666
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 667,
    "end": 668
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 669,
    "end": 673
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 673,
    "end": 674
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 675,
    "end": 676
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 677,
    "end": 678
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 678,
    "end": 679
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 679,
    "end": 680
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 681,
    "end": 685
  },
  {
    "type": "Identifier",
    "value": "R3",
    "start": 686,
    "end": 688
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 689,
    "end": 690
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 691,
    "end": 698
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 698,
    "end": 699
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 699,
    "end": 701
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 701,
    "end": 702
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 703,
    "end": 704
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 705,
    "end": 709
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 709,
    "end": 710
  },
  {
    "type": "Identifier",
    "value": "StrE",
    "start": 711,
    "end": 715
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 715,
    "end": 716
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 716,
    "end": 717
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 718,
    "end": 719
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 719,
    "end": 720
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 720,
    "end": 721
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 722,
    "end": 726
  },
  {
    "type": "Identifier",
    "value": "R4",
    "start": 727,
    "end": 729
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 730,
    "end": 731
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 732,
    "end": 739
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 739,
    "end": 740
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 740,
    "end": 742
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 742,
    "end": 743
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 744,
    "end": 745
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 746,
    "end": 750
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 750,
    "end": 751
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 752,
    "end": 755
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 756,
    "end": 757
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 757,
    "end": 758
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 758,
    "end": 759
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 760,
    "end": 764
  },
  {
    "type": "Identifier",
    "value": "R5",
    "start": 765,
    "end": 767
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 768,
    "end": 769
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 770,
    "end": 777
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 777,
    "end": 778
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 778,
    "end": 780
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 780,
    "end": 781
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 782,
    "end": 783
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 784,
    "end": 788
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 788,
    "end": 789
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 790,
    "end": 796
  },
  {
    "type": "Identifier",
    "value": "sym1",
    "start": 797,
    "end": 801
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 802,
    "end": 803
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 803,
    "end": 804
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 804,
    "end": 805
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 806,
    "end": 810
  },
  {
    "type": "Identifier",
    "value": "R6",
    "start": 811,
    "end": 813
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 814,
    "end": 815
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 816,
    "end": 823
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 823,
    "end": 824
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 824,
    "end": 826
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 826,
    "end": 827
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 828,
    "end": 829
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 830,
    "end": 834
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 834,
    "end": 835
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 836,
    "end": 842
  },
  {
    "type": "Identifier",
    "value": "sym2",
    "start": 843,
    "end": 847
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 848,
    "end": 849
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 849,
    "end": 850
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 850,
    "end": 851
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 852,
    "end": 856
  },
  {
    "type": "Identifier",
    "value": "R7",
    "start": 857,
    "end": 859
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 860,
    "end": 861
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 862,
    "end": 869
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 869,
    "end": 870
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 870,
    "end": 872
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 872,
    "end": 873
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 874,
    "end": 875
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 876,
    "end": 880
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 880,
    "end": 881
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 882,
    "end": 889
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 890,
    "end": 891
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 891,
    "end": 892
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 892,
    "end": 893
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 894,
    "end": 898
  },
  {
    "type": "Identifier",
    "value": "R8",
    "start": 899,
    "end": 901
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 902,
    "end": 903
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 904,
    "end": 911
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 911,
    "end": 912
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 912,
    "end": 914
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 914,
    "end": 915
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 916,
    "end": 917
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 918,
    "end": 922
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 922,
    "end": 923
  },
  {
    "type": "Null",
    "value": "null",
    "start": 924,
    "end": 928
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 929,
    "end": 930
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 930,
    "end": 931
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 931,
    "end": 932
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 933,
    "end": 937
  },
  {
    "type": "Identifier",
    "value": "R9",
    "start": 938,
    "end": 940
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 941,
    "end": 942
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 943,
    "end": 950
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 950,
    "end": 951
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 951,
    "end": 953
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 953,
    "end": 954
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 955,
    "end": 956
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 957,
    "end": 961
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 961,
    "end": 962
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 963,
    "end": 972
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 973,
    "end": 974
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 974,
    "end": 975
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 975,
    "end": 976
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 977,
    "end": 981
  },
  {
    "type": "Identifier",
    "value": "R10",
    "start": 982,
    "end": 985
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 986,
    "end": 987
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 988,
    "end": 995
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 995,
    "end": 996
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 996,
    "end": 998
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 998,
    "end": 999
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1000,
    "end": 1001
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1002,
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
    "value": "never",
    "start": 1008,
    "end": 1013
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1014,
    "end": 1015
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1015,
    "end": 1016
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1016,
    "end": 1017
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1018,
    "end": 1022
  },
  {
    "type": "Identifier",
    "value": "R11",
    "start": 1023,
    "end": 1026
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1027,
    "end": 1028
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1029,
    "end": 1036
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1036,
    "end": 1037
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1037,
    "end": 1039
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1039,
    "end": 1040
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1041,
    "end": 1042
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1043,
    "end": 1047
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1047,
    "end": 1048
  },
  {
    "type": "String",
    "value": "'opt'",
    "start": 1049,
    "end": 1054
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1055,
    "end": 1056
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1056,
    "end": 1057
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1057,
    "end": 1058
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1059,
    "end": 1063
  },
  {
    "type": "Identifier",
    "value": "R12",
    "start": 1064,
    "end": 1067
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1068,
    "end": 1069
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1070,
    "end": 1077
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1077,
    "end": 1078
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1078,
    "end": 1080
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1080,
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
    "value": "kind",
    "start": 1084,
    "end": 1088
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1088,
    "end": 1089
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1089,
    "end": 1090
  },
  {
    "type": "String",
    "value": "'opt'",
    "start": 1091,
    "end": 1096
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1097,
    "end": 1098
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1098,
    "end": 1099
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1099,
    "end": 1100
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1101,
    "end": 1105
  },
  {
    "type": "Identifier",
    "value": "R13",
    "start": 1106,
    "end": 1109
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1110,
    "end": 1111
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1112,
    "end": 1119
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1119,
    "end": 1120
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1120,
    "end": 1122
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1122,
    "end": 1123
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1124,
    "end": 1125
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1126,
    "end": 1130
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1130,
    "end": 1131
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 1132,
    "end": 1135
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1136,
    "end": 1137
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1137,
    "end": 1138
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1138,
    "end": 1139
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1140,
    "end": 1144
  },
  {
    "type": "Identifier",
    "value": "R14",
    "start": 1145,
    "end": 1148
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1149,
    "end": 1150
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1151,
    "end": 1158
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1158,
    "end": 1159
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1159,
    "end": 1161
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1161,
    "end": 1162
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1163,
    "end": 1164
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1165,
    "end": 1169
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1169,
    "end": 1170
  },
  {
    "type": "String",
    "value": "'y'",
    "start": 1171,
    "end": 1174
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1174,
    "end": 1175
  },
  {
    "type": "Identifier",
    "value": "m",
    "start": 1176,
    "end": 1177
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1177,
    "end": 1178
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1179,
    "end": 1185
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1186,
    "end": 1187
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1187,
    "end": 1188
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1188,
    "end": 1189
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1190,
    "end": 1194
  },
  {
    "type": "Identifier",
    "value": "R15",
    "start": 1195,
    "end": 1198
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1199,
    "end": 1200
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1201,
    "end": 1208
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1208,
    "end": 1209
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1209,
    "end": 1211
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1211,
    "end": 1212
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1213,
    "end": 1214
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1215,
    "end": 1219
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1219,
    "end": 1220
  },
  {
    "type": "String",
    "value": "'branded'",
    "start": 1221,
    "end": 1230
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1231,
    "end": 1232
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1232,
    "end": 1233
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1233,
    "end": 1234
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1235,
    "end": 1239
  },
  {
    "type": "Identifier",
    "value": "R16",
    "start": 1240,
    "end": 1243
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1244,
    "end": 1245
  },
  {
    "type": "Identifier",
    "value": "Exclude",
    "start": 1246,
    "end": 1253
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1253,
    "end": 1254
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1254,
    "end": 1256
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1256,
    "end": 1257
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1258,
    "end": 1259
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1260,
    "end": 1264
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1264,
    "end": 1265
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 1266,
    "end": 1269
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1270,
    "end": 1271
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 1272,
    "end": 1275
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1276,
    "end": 1277
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1277,
    "end": 1278
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1278,
    "end": 1279
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1280,
    "end": 1284
  },
  {
    "type": "Identifier",
    "value": "R17",
    "start": 1285,
    "end": 1288
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1289,
    "end": 1290
  },
  {
    "type": "Identifier",
    "value": "Exclude",
    "start": 1291,
    "end": 1298
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1298,
    "end": 1299
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1299,
    "end": 1301
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1301,
    "end": 1302
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1303,
    "end": 1304
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1305,
    "end": 1309
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1309,
    "end": 1310
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1311,
    "end": 1317
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1318,
    "end": 1319
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1319,
    "end": 1320
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1320,
    "end": 1321
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1322,
    "end": 1326
  },
  {
    "type": "Identifier",
    "value": "R18",
    "start": 1327,
    "end": 1330
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1331,
    "end": 1332
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1333,
    "end": 1340
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1340,
    "end": 1341
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1341,
    "end": 1343
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1343,
    "end": 1344
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1345,
    "end": 1346
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1347,
    "end": 1351
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1351,
    "end": 1352
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1353,
    "end": 1359
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1360,
    "end": 1361
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1361,
    "end": 1362
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1362,
    "end": 1363
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1364,
    "end": 1368
  },
  {
    "type": "Identifier",
    "value": "R19",
    "start": 1369,
    "end": 1372
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1373,
    "end": 1374
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1375,
    "end": 1382
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1382,
    "end": 1383
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1383,
    "end": 1385
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1385,
    "end": 1386
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1387,
    "end": 1388
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1389,
    "end": 1393
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1393,
    "end": 1394
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1395,
    "end": 1396
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1397,
    "end": 1398
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 1399,
    "end": 1400
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1401,
    "end": 1402
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 1403,
    "end": 1406
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1407,
    "end": 1408
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 1409,
    "end": 1412
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1413,
    "end": 1414
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 1415,
    "end": 1418
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1419,
    "end": 1420
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1420,
    "end": 1421
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1421,
    "end": 1422
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1423,
    "end": 1427
  },
  {
    "type": "Identifier",
    "value": "R20",
    "start": 1428,
    "end": 1431
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1432,
    "end": 1433
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1434,
    "end": 1441
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1441,
    "end": 1442
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1442,
    "end": 1444
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1444,
    "end": 1445
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1446,
    "end": 1447
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1448,
    "end": 1452
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1452,
    "end": 1453
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 1454,
    "end": 1457
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1457,
    "end": 1458
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1459,
    "end": 1460
  },
  {
    "type": "Identifier",
    "value": "k",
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
    "value": "string",
    "start": 1463,
    "end": 1469
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1469,
    "end": 1470
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1470,
    "end": 1471
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 1472,
    "end": 1479
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1480,
    "end": 1481
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1481,
    "end": 1482
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1482,
    "end": 1483
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1484,
    "end": 1488
  },
  {
    "type": "Identifier",
    "value": "R21",
    "start": 1489,
    "end": 1492
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1493,
    "end": 1494
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 1495,
    "end": 1502
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1502,
    "end": 1503
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1503,
    "end": 1505
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1505,
    "end": 1506
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1507,
    "end": 1508
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 1509,
    "end": 1510
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1510,
    "end": 1511
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1512,
    "end": 1518
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1518,
    "end": 1519
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1520,
    "end": 1524
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1524,
    "end": 1525
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 1526,
    "end": 1529
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1530,
    "end": 1531
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1531,
    "end": 1532
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1532,
    "end": 1533
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1535,
    "end": 1539
  },
  {
    "type": "Identifier",
    "value": "Classify",
    "start": 1540,
    "end": 1548
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1548,
    "end": 1549
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1549,
    "end": 1550
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1550,
    "end": 1551
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1552,
    "end": 1553
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1554,
    "end": 1555
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1556,
    "end": 1563
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1564,
    "end": 1565
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1566,
    "end": 1570
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1570,
    "end": 1571
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1572,
    "end": 1573
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1574,
    "end": 1575
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1576,
    "end": 1577
  },
  {
    "type": "String",
    "value": "'one'",
    "start": 1578,
    "end": 1583
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1584,
    "end": 1585
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1586,
    "end": 1587
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1588,
    "end": 1595
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1596,
    "end": 1597
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1598,
    "end": 1602
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1602,
    "end": 1603
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 1604,
    "end": 1607
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1608,
    "end": 1609
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1610,
    "end": 1611
  },
  {
    "type": "String",
    "value": "'letter'",
    "start": 1612,
    "end": 1620
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1621,
    "end": 1622
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1623,
    "end": 1624
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1625,
    "end": 1632
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1633,
    "end": 1634
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1635,
    "end": 1639
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1639,
    "end": 1640
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1641,
    "end": 1645
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1646,
    "end": 1647
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1648,
    "end": 1649
  },
  {
    "type": "String",
    "value": "'yes'",
    "start": 1650,
    "end": 1655
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1656,
    "end": 1657
  },
  {
    "type": "String",
    "value": "'other'",
    "start": 1658,
    "end": 1665
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1665,
    "end": 1666
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1667,
    "end": 1671
  },
  {
    "type": "Identifier",
    "value": "R22",
    "start": 1672,
    "end": 1675
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1676,
    "end": 1677
  },
  {
    "type": "Identifier",
    "value": "Classify",
    "start": 1678,
    "end": 1686
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1686,
    "end": 1687
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1687,
    "end": 1689
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1689,
    "end": 1690
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1690,
    "end": 1691
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1692,
    "end": 1696
  },
  {
    "type": "Identifier",
    "value": "PickKind",
    "start": 1697,
    "end": 1705
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1705,
    "end": 1706
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1706,
    "end": 1707
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1707,
    "end": 1708
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1709,
    "end": 1710
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1710,
    "end": 1711
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1712,
    "end": 1713
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1714,
    "end": 1715
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1716,
    "end": 1723
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1724,
    "end": 1725
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1726,
    "end": 1730
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1730,
    "end": 1731
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1732,
    "end": 1733
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1734,
    "end": 1735
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1736,
    "end": 1737
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1738,
    "end": 1739
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1740,
    "end": 1741
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 1742,
    "end": 1747
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1747,
    "end": 1748
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1749,
    "end": 1753
  },
  {
    "type": "Identifier",
    "value": "R23",
    "start": 1754,
    "end": 1757
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1758,
    "end": 1759
  },
  {
    "type": "Identifier",
    "value": "PickKind",
    "start": 1760,
    "end": 1768
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1768,
    "end": 1769
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1769,
    "end": 1771
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1771,
    "end": 1772
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 1773,
    "end": 1774
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1774,
    "end": 1775
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1775,
    "end": 1776
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1777,
    "end": 1781
  },
  {
    "type": "Identifier",
    "value": "Payload",
    "start": 1782,
    "end": 1789
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1789,
    "end": 1790
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1790,
    "end": 1791
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1791,
    "end": 1792
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1793,
    "end": 1794
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1794,
    "end": 1795
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1796,
    "end": 1797
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1798,
    "end": 1799
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1800,
    "end": 1807
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1808,
    "end": 1809
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1810,
    "end": 1814
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1814,
    "end": 1815
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1816,
    "end": 1817
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1818,
    "end": 1819
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1820,
    "end": 1821
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1822,
    "end": 1823
  },
  {
    "type": "Identifier",
    "value": "wrapped",
    "start": 1824,
    "end": 1831
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1831,
    "end": 1832
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1833,
    "end": 1834
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1835,
    "end": 1836
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1837,
    "end": 1838
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1839,
    "end": 1840
  },
  {
    "type": "Identifier",
    "value": "other",
    "start": 1841,
    "end": 1846
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1846,
    "end": 1847
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1848,
    "end": 1849
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1849,
    "end": 1850
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 1850,
    "end": 1856
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1857,
    "end": 1858
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 1859,
    "end": 1864
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1865,
    "end": 1866
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1866,
    "end": 1867
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1868,
    "end": 1869
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1869,
    "end": 1870
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1871,
    "end": 1875
  },
  {
    "type": "Identifier",
    "value": "R24",
    "start": 1876,
    "end": 1879
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1880,
    "end": 1881
  },
  {
    "type": "Identifier",
    "value": "Payload",
    "start": 1882,
    "end": 1889
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1889,
    "end": 1890
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 1890,
    "end": 1892
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1892,
    "end": 1893
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 1894,
    "end": 1897
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1897,
    "end": 1898
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1898,
    "end": 1899
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 1901,
    "end": 1906
  },
  {
    "type": "Identifier",
    "value": "Priv",
    "start": 1907,
    "end": 1911
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1912,
    "end": 1913
  },
  {
    "type": "Keyword",
    "value": "private",
    "start": 1914,
    "end": 1921
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 1922,
    "end": 1923
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1924,
    "end": 1925
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1926,
    "end": 1927
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1927,
    "end": 1928
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1929,
    "end": 1933
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1933,
    "end": 1934
  },
  {
    "type": "String",
    "value": "'cls'",
    "start": 1935,
    "end": 1940
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1941,
    "end": 1942
  },
  {
    "type": "String",
    "value": "'cls'",
    "start": 1943,
    "end": 1948
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1948,
    "end": 1949
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1950,
    "end": 1951
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 1952,
    "end": 1957
  },
  {
    "type": "Identifier",
    "value": "Prot",
    "start": 1958,
    "end": 1962
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1963,
    "end": 1964
  },
  {
    "type": "Keyword",
    "value": "protected",
    "start": 1965,
    "end": 1974
  },
  {
    "type": "Identifier",
    "value": "q",
    "start": 1975,
    "end": 1976
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1977,
    "end": 1978
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1979,
    "end": 1980
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1980,
    "end": 1981
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 1982,
    "end": 1986
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1986,
    "end": 1987
  },
  {
    "type": "String",
    "value": "'cls2'",
    "start": 1988,
    "end": 1994
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1995,
    "end": 1996
  },
  {
    "type": "String",
    "value": "'cls2'",
    "start": 1997,
    "end": 2003
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2003,
    "end": 2004
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2005,
    "end": 2006
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2007,
    "end": 2011
  },
  {
    "type": "Identifier",
    "value": "U2",
    "start": 2012,
    "end": 2014
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2015,
    "end": 2016
  },
  {
    "type": "Identifier",
    "value": "Priv",
    "start": 2017,
    "end": 2021
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2022,
    "end": 2023
  },
  {
    "type": "Identifier",
    "value": "Prot",
    "start": 2024,
    "end": 2028
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2029,
    "end": 2030
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2031,
    "end": 2032
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 2033,
    "end": 2037
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2037,
    "end": 2038
  },
  {
    "type": "String",
    "value": "'cls'",
    "start": 2039,
    "end": 2044
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2044,
    "end": 2045
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 2046,
    "end": 2047
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2047,
    "end": 2048
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2049,
    "end": 2055
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2056,
    "end": 2057
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2058,
    "end": 2059
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2060,
    "end": 2061
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 2062,
    "end": 2066
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2066,
    "end": 2067
  },
  {
    "type": "String",
    "value": "'cls2'",
    "start": 2068,
    "end": 2074
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2074,
    "end": 2075
  },
  {
    "type": "Identifier",
    "value": "q",
    "start": 2076,
    "end": 2077
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2077,
    "end": 2078
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2079,
    "end": 2085
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2086,
    "end": 2087
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2087,
    "end": 2088
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2089,
    "end": 2093
  },
  {
    "type": "Identifier",
    "value": "R25",
    "start": 2094,
    "end": 2097
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2098,
    "end": 2099
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 2100,
    "end": 2107
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2107,
    "end": 2108
  },
  {
    "type": "Identifier",
    "value": "U2",
    "start": 2108,
    "end": 2110
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2110,
    "end": 2111
  },
  {
    "type": "Identifier",
    "value": "Priv",
    "start": 2112,
    "end": 2116
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2116,
    "end": 2117
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2117,
    "end": 2118
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2119,
    "end": 2123
  },
  {
    "type": "Identifier",
    "value": "R26",
    "start": 2124,
    "end": 2127
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2128,
    "end": 2129
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 2130,
    "end": 2137
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2137,
    "end": 2138
  },
  {
    "type": "Identifier",
    "value": "U2",
    "start": 2138,
    "end": 2140
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2140,
    "end": 2141
  },
  {
    "type": "Identifier",
    "value": "Prot",
    "start": 2142,
    "end": 2146
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2146,
    "end": 2147
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2147,
    "end": 2148
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2149,
    "end": 2153
  },
  {
    "type": "Identifier",
    "value": "R27",
    "start": 2154,
    "end": 2157
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2158,
    "end": 2159
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 2160,
    "end": 2167
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2167,
    "end": 2168
  },
  {
    "type": "Identifier",
    "value": "U2",
    "start": 2168,
    "end": 2170
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2170,
    "end": 2171
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2172,
    "end": 2173
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 2174,
    "end": 2178
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2178,
    "end": 2179
  },
  {
    "type": "String",
    "value": "'cls'",
    "start": 2180,
    "end": 2185
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2186,
    "end": 2187
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2187,
    "end": 2188
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2188,
    "end": 2189
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2191,
    "end": 2195
  },
  {
    "type": "Identifier",
    "value": "Tagged",
    "start": 2196,
    "end": 2202
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2202,
    "end": 2203
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 2203,
    "end": 2204
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2205,
    "end": 2212
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2213,
    "end": 2219
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2219,
    "end": 2220
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2221,
    "end": 2222
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2223,
    "end": 2224
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 2225,
    "end": 2229
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2229,
    "end": 2230
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 2231,
    "end": 2232
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2232,
    "end": 2233
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 2234,
    "end": 2237
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2237,
    "end": 2238
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2239,
    "end": 2243
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2244,
    "end": 2245
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2245,
    "end": 2246
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2247,
    "end": 2251
  },
  {
    "type": "Identifier",
    "value": "U3",
    "start": 2252,
    "end": 2254
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2255,
    "end": 2256
  },
  {
    "type": "Identifier",
    "value": "Tagged",
    "start": 2257,
    "end": 2263
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2263,
    "end": 2264
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 2264,
    "end": 2267
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2267,
    "end": 2268
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2269,
    "end": 2270
  },
  {
    "type": "Identifier",
    "value": "Tagged",
    "start": 2271,
    "end": 2277
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2277,
    "end": 2278
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 2278,
    "end": 2281
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2281,
    "end": 2282
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2283,
    "end": 2284
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2285,
    "end": 2286
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 2287,
    "end": 2291
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2291,
    "end": 2292
  },
  {
    "type": "String",
    "value": "'c'",
    "start": 2293,
    "end": 2296
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2296,
    "end": 2297
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 2298,
    "end": 2301
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2301,
    "end": 2302
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2303,
    "end": 2307
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2308,
    "end": 2309
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2309,
    "end": 2310
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2311,
    "end": 2315
  },
  {
    "type": "Identifier",
    "value": "R28",
    "start": 2316,
    "end": 2319
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2320,
    "end": 2321
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 2322,
    "end": 2329
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2329,
    "end": 2330
  },
  {
    "type": "Identifier",
    "value": "U3",
    "start": 2330,
    "end": 2332
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2332,
    "end": 2333
  },
  {
    "type": "Identifier",
    "value": "Tagged",
    "start": 2334,
    "end": 2340
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2340,
    "end": 2341
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 2341,
    "end": 2344
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2344,
    "end": 2345
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2345,
    "end": 2346
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2346,
    "end": 2347
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2348,
    "end": 2352
  },
  {
    "type": "Identifier",
    "value": "R29",
    "start": 2353,
    "end": 2356
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2357,
    "end": 2358
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 2359,
    "end": 2366
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2366,
    "end": 2367
  },
  {
    "type": "Identifier",
    "value": "U3",
    "start": 2367,
    "end": 2369
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2369,
    "end": 2370
  },
  {
    "type": "Identifier",
    "value": "Tagged",
    "start": 2371,
    "end": 2377
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2377,
    "end": 2378
  },
  {
    "type": "String",
    "value": "'c'",
    "start": 2378,
    "end": 2381
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2381,
    "end": 2382
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2382,
    "end": 2383
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2383,
    "end": 2384
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2386,
    "end": 2390
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 2391,
    "end": 2397
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2398,
    "end": 2399
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2400,
    "end": 2401
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2402,
    "end": 2403
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 2403,
    "end": 2404
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 2405,
    "end": 2407
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 2408,
    "end": 2411
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2412,
    "end": 2413
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 2414,
    "end": 2417
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2418,
    "end": 2419
  },
  {
    "type": "String",
    "value": "'y'",
    "start": 2420,
    "end": 2423
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2424,
    "end": 2425
  },
  {
    "type": "String",
    "value": "'opt'",
    "start": 2426,
    "end": 2431
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2432,
    "end": 2433
  },
  {
    "type": "String",
    "value": "'b'",
    "start": 2434,
    "end": 2437
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2437,
    "end": 2438
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2438,
    "end": 2439
  },
  {
    "type": "Identifier",
    "value": "Extract",
    "start": 2440,
    "end": 2447
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2447,
    "end": 2448
  },
  {
    "type": "Identifier",
    "value": "U1",
    "start": 2448,
    "end": 2450
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2450,
    "end": 2451
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2452,
    "end": 2453
  },
  {
    "type": "Identifier",
    "value": "kind",
    "start": 2454,
    "end": 2458
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2458,
    "end": 2459
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 2460,
    "end": 2461
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2462,
    "end": 2463
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2463,
    "end": 2464
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2465,
    "end": 2466
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2466,
    "end": 2467
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2469,
    "end": 2476
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2477,
    "end": 2485
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2486,
    "end": 2490
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2490,
    "end": 2491
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2491,
    "end": 2492
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2492,
    "end": 2493
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2493,
    "end": 2494
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2494,
    "end": 2495
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2495,
    "end": 2496
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2497,
    "end": 2498
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2498,
    "end": 2499
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2499,
    "end": 2500
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2501,
    "end": 2505
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2505,
    "end": 2506
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2507,
    "end": 2511
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2512,
    "end": 2516
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2517,
    "end": 2518
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2519,
    "end": 2520
  },
  {
    "type": "Identifier",
    "value": "nope",
    "start": 2521,
    "end": 2525
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2525,
    "end": 2526
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2527,
    "end": 2531
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2532,
    "end": 2533
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2533,
    "end": 2534
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2535,
    "end": 2539
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2539,
    "end": 2540
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2540,
    "end": 2544
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2544,
    "end": 2545
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2545,
    "end": 2546
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2546,
    "end": 2550
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2550,
    "end": 2551
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2552,
    "end": 2554
  },
  {
    "type": "Identifier",
    "value": "R1",
    "start": 2555,
    "end": 2557
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2557,
    "end": 2558
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2558,
    "end": 2559
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2560,
    "end": 2564
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2564,
    "end": 2565
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2565,
    "end": 2569
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2569,
    "end": 2570
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2570,
    "end": 2571
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2571,
    "end": 2575
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2575,
    "end": 2576
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2577,
    "end": 2579
  },
  {
    "type": "Identifier",
    "value": "R1",
    "start": 2580,
    "end": 2582
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2582,
    "end": 2583
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 2583,
    "end": 2589
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 2590,
    "end": 2591
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 2592,
    "end": 2597
  },
  {
    "type": "Identifier",
    "value": "R1",
    "start": 2598,
    "end": 2600
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2600,
    "end": 2601
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2601,
    "end": 2602
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2602,
    "end": 2603
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2604,
    "end": 2608
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2608,
    "end": 2609
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2609,
    "end": 2613
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2613,
    "end": 2614
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2614,
    "end": 2615
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2615,
    "end": 2619
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2619,
    "end": 2620
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2621,
    "end": 2623
  },
  {
    "type": "Identifier",
    "value": "R2",
    "start": 2624,
    "end": 2626
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2626,
    "end": 2627
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2627,
    "end": 2628
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2629,
    "end": 2633
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2633,
    "end": 2634
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2634,
    "end": 2638
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2638,
    "end": 2639
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2639,
    "end": 2640
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2640,
    "end": 2644
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2644,
    "end": 2645
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2646,
    "end": 2648
  },
  {
    "type": "Identifier",
    "value": "R2",
    "start": 2649,
    "end": 2651
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2651,
    "end": 2652
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 2652,
    "end": 2658
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 2659,
    "end": 2660
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 2661,
    "end": 2666
  },
  {
    "type": "Identifier",
    "value": "R2",
    "start": 2667,
    "end": 2669
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2669,
    "end": 2670
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2670,
    "end": 2671
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2671,
    "end": 2672
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2673,
    "end": 2677
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2677,
    "end": 2678
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2678,
    "end": 2682
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2682,
    "end": 2683
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2683,
    "end": 2684
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2684,
    "end": 2688
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2688,
    "end": 2689
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2690,
    "end": 2692
  },
  {
    "type": "Identifier",
    "value": "R3",
    "start": 2693,
    "end": 2695
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2695,
    "end": 2696
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2696,
    "end": 2697
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2698,
    "end": 2702
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2702,
    "end": 2703
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2703,
    "end": 2707
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2707,
    "end": 2708
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2708,
    "end": 2709
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2709,
    "end": 2713
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2713,
    "end": 2714
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2715,
    "end": 2717
  },
  {
    "type": "Identifier",
    "value": "R3",
    "start": 2718,
    "end": 2720
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2720,
    "end": 2721
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 2721,
    "end": 2727
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 2728,
    "end": 2729
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 2730,
    "end": 2735
  },
  {
    "type": "Identifier",
    "value": "R3",
    "start": 2736,
    "end": 2738
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2738,
    "end": 2739
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2739,
    "end": 2740
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2740,
    "end": 2741
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2742,
    "end": 2746
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2746,
    "end": 2747
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2747,
    "end": 2751
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2751,
    "end": 2752
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2752,
    "end": 2753
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2753,
    "end": 2757
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2757,
    "end": 2758
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2759,
    "end": 2761
  },
  {
    "type": "Identifier",
    "value": "R4",
    "start": 2762,
    "end": 2764
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2764,
    "end": 2765
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2765,
    "end": 2766
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2767,
    "end": 2771
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2771,
    "end": 2772
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2772,
    "end": 2776
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2776,
    "end": 2777
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2777,
    "end": 2778
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2778,
    "end": 2782
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2782,
    "end": 2783
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2784,
    "end": 2786
  },
  {
    "type": "Identifier",
    "value": "R4",
    "start": 2787,
    "end": 2789
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2789,
    "end": 2790
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 2790,
    "end": 2796
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 2797,
    "end": 2798
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 2799,
    "end": 2804
  },
  {
    "type": "Identifier",
    "value": "R4",
    "start": 2805,
    "end": 2807
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2807,
    "end": 2808
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2808,
    "end": 2809
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2809,
    "end": 2810
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2811,
    "end": 2815
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2815,
    "end": 2816
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2816,
    "end": 2820
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2820,
    "end": 2821
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2821,
    "end": 2822
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2822,
    "end": 2826
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2826,
    "end": 2827
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2828,
    "end": 2830
  },
  {
    "type": "Identifier",
    "value": "R5",
    "start": 2831,
    "end": 2833
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2833,
    "end": 2834
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2834,
    "end": 2835
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2836,
    "end": 2840
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2840,
    "end": 2841
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2841,
    "end": 2845
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2845,
    "end": 2846
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2846,
    "end": 2847
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2847,
    "end": 2851
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2851,
    "end": 2852
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2853,
    "end": 2855
  },
  {
    "type": "Identifier",
    "value": "R5",
    "start": 2856,
    "end": 2858
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2858,
    "end": 2859
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 2859,
    "end": 2865
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 2866,
    "end": 2867
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 2868,
    "end": 2873
  },
  {
    "type": "Identifier",
    "value": "R5",
    "start": 2874,
    "end": 2876
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2876,
    "end": 2877
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2877,
    "end": 2878
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2878,
    "end": 2879
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2880,
    "end": 2884
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2884,
    "end": 2885
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2885,
    "end": 2889
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2889,
    "end": 2890
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2890,
    "end": 2891
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2891,
    "end": 2895
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2895,
    "end": 2896
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2897,
    "end": 2899
  },
  {
    "type": "Identifier",
    "value": "R6",
    "start": 2900,
    "end": 2902
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2902,
    "end": 2903
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2903,
    "end": 2904
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2905,
    "end": 2909
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2909,
    "end": 2910
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2910,
    "end": 2914
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2914,
    "end": 2915
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2915,
    "end": 2916
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2916,
    "end": 2920
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2920,
    "end": 2921
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2922,
    "end": 2924
  },
  {
    "type": "Identifier",
    "value": "R6",
    "start": 2925,
    "end": 2927
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2927,
    "end": 2928
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 2928,
    "end": 2934
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 2935,
    "end": 2936
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 2937,
    "end": 2942
  },
  {
    "type": "Identifier",
    "value": "R6",
    "start": 2943,
    "end": 2945
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2945,
    "end": 2946
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2946,
    "end": 2947
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2947,
    "end": 2948
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2949,
    "end": 2953
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2953,
    "end": 2954
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2954,
    "end": 2958
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2958,
    "end": 2959
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2959,
    "end": 2960
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2960,
    "end": 2964
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2964,
    "end": 2965
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2966,
    "end": 2968
  },
  {
    "type": "Identifier",
    "value": "R7",
    "start": 2969,
    "end": 2971
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2971,
    "end": 2972
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2972,
    "end": 2973
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 2974,
    "end": 2978
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2978,
    "end": 2979
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 2979,
    "end": 2983
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2983,
    "end": 2984
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2984,
    "end": 2985
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2985,
    "end": 2989
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 2989,
    "end": 2990
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 2991,
    "end": 2993
  },
  {
    "type": "Identifier",
    "value": "R7",
    "start": 2994,
    "end": 2996
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2996,
    "end": 2997
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 2997,
    "end": 3003
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3004,
    "end": 3005
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3006,
    "end": 3011
  },
  {
    "type": "Identifier",
    "value": "R7",
    "start": 3012,
    "end": 3014
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3014,
    "end": 3015
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3015,
    "end": 3016
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3016,
    "end": 3017
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3018,
    "end": 3022
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3022,
    "end": 3023
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3023,
    "end": 3027
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3027,
    "end": 3028
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3028,
    "end": 3029
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3029,
    "end": 3033
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3033,
    "end": 3034
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3035,
    "end": 3037
  },
  {
    "type": "Identifier",
    "value": "R8",
    "start": 3038,
    "end": 3040
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3040,
    "end": 3041
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3041,
    "end": 3042
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3043,
    "end": 3047
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3047,
    "end": 3048
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3048,
    "end": 3052
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3052,
    "end": 3053
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3053,
    "end": 3054
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3054,
    "end": 3058
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3058,
    "end": 3059
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3060,
    "end": 3062
  },
  {
    "type": "Identifier",
    "value": "R8",
    "start": 3063,
    "end": 3065
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3065,
    "end": 3066
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3066,
    "end": 3072
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3073,
    "end": 3074
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3075,
    "end": 3080
  },
  {
    "type": "Identifier",
    "value": "R8",
    "start": 3081,
    "end": 3083
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3083,
    "end": 3084
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3084,
    "end": 3085
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3085,
    "end": 3086
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3087,
    "end": 3091
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3091,
    "end": 3092
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3092,
    "end": 3096
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3096,
    "end": 3097
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3097,
    "end": 3098
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3098,
    "end": 3102
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3102,
    "end": 3103
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3104,
    "end": 3106
  },
  {
    "type": "Identifier",
    "value": "R9",
    "start": 3107,
    "end": 3109
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3109,
    "end": 3110
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3110,
    "end": 3111
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3112,
    "end": 3116
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3116,
    "end": 3117
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3117,
    "end": 3121
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3121,
    "end": 3122
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3122,
    "end": 3123
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3123,
    "end": 3127
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3127,
    "end": 3128
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3129,
    "end": 3131
  },
  {
    "type": "Identifier",
    "value": "R9",
    "start": 3132,
    "end": 3134
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3134,
    "end": 3135
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3135,
    "end": 3141
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3142,
    "end": 3143
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3144,
    "end": 3149
  },
  {
    "type": "Identifier",
    "value": "R9",
    "start": 3150,
    "end": 3152
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3152,
    "end": 3153
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3153,
    "end": 3154
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3154,
    "end": 3155
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3156,
    "end": 3160
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3160,
    "end": 3161
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3161,
    "end": 3165
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3165,
    "end": 3166
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3166,
    "end": 3167
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3167,
    "end": 3171
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3171,
    "end": 3172
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3173,
    "end": 3175
  },
  {
    "type": "Identifier",
    "value": "R10",
    "start": 3176,
    "end": 3179
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3179,
    "end": 3180
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3180,
    "end": 3181
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3182,
    "end": 3186
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3186,
    "end": 3187
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3187,
    "end": 3191
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3191,
    "end": 3192
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3192,
    "end": 3193
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3193,
    "end": 3197
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3197,
    "end": 3198
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3199,
    "end": 3201
  },
  {
    "type": "Identifier",
    "value": "R10",
    "start": 3202,
    "end": 3205
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3205,
    "end": 3206
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3206,
    "end": 3212
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3213,
    "end": 3214
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3215,
    "end": 3220
  },
  {
    "type": "Identifier",
    "value": "R10",
    "start": 3221,
    "end": 3224
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3224,
    "end": 3225
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3225,
    "end": 3226
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3226,
    "end": 3227
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3228,
    "end": 3232
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3232,
    "end": 3233
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3233,
    "end": 3237
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3237,
    "end": 3238
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3238,
    "end": 3239
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3239,
    "end": 3243
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3243,
    "end": 3244
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3245,
    "end": 3247
  },
  {
    "type": "Identifier",
    "value": "R11",
    "start": 3248,
    "end": 3251
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3251,
    "end": 3252
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3252,
    "end": 3253
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3254,
    "end": 3258
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3258,
    "end": 3259
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3259,
    "end": 3263
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3263,
    "end": 3264
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3264,
    "end": 3265
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3265,
    "end": 3269
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3269,
    "end": 3270
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3271,
    "end": 3273
  },
  {
    "type": "Identifier",
    "value": "R11",
    "start": 3274,
    "end": 3277
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3277,
    "end": 3278
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3278,
    "end": 3284
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3285,
    "end": 3286
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3287,
    "end": 3292
  },
  {
    "type": "Identifier",
    "value": "R11",
    "start": 3293,
    "end": 3296
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3296,
    "end": 3297
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3297,
    "end": 3298
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3298,
    "end": 3299
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3300,
    "end": 3304
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3304,
    "end": 3305
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3305,
    "end": 3309
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3309,
    "end": 3310
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3310,
    "end": 3311
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3311,
    "end": 3315
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3315,
    "end": 3316
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3317,
    "end": 3319
  },
  {
    "type": "Identifier",
    "value": "R12",
    "start": 3320,
    "end": 3323
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3323,
    "end": 3324
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3324,
    "end": 3325
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3326,
    "end": 3330
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3330,
    "end": 3331
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3331,
    "end": 3335
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3335,
    "end": 3336
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3336,
    "end": 3337
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3337,
    "end": 3341
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3341,
    "end": 3342
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3343,
    "end": 3345
  },
  {
    "type": "Identifier",
    "value": "R12",
    "start": 3346,
    "end": 3349
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3349,
    "end": 3350
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3350,
    "end": 3356
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3357,
    "end": 3358
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3359,
    "end": 3364
  },
  {
    "type": "Identifier",
    "value": "R12",
    "start": 3365,
    "end": 3368
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3368,
    "end": 3369
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3369,
    "end": 3370
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3370,
    "end": 3371
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3372,
    "end": 3376
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3376,
    "end": 3377
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3377,
    "end": 3381
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3381,
    "end": 3382
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3382,
    "end": 3383
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3383,
    "end": 3387
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3387,
    "end": 3388
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3389,
    "end": 3391
  },
  {
    "type": "Identifier",
    "value": "R13",
    "start": 3392,
    "end": 3395
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3395,
    "end": 3396
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3396,
    "end": 3397
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3398,
    "end": 3402
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3402,
    "end": 3403
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3403,
    "end": 3407
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3407,
    "end": 3408
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3408,
    "end": 3409
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3409,
    "end": 3413
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3413,
    "end": 3414
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3415,
    "end": 3417
  },
  {
    "type": "Identifier",
    "value": "R13",
    "start": 3418,
    "end": 3421
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3421,
    "end": 3422
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3422,
    "end": 3428
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3429,
    "end": 3430
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3431,
    "end": 3436
  },
  {
    "type": "Identifier",
    "value": "R13",
    "start": 3437,
    "end": 3440
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3440,
    "end": 3441
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3441,
    "end": 3442
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3442,
    "end": 3443
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3444,
    "end": 3448
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3448,
    "end": 3449
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3449,
    "end": 3453
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3453,
    "end": 3454
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3454,
    "end": 3455
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3455,
    "end": 3459
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3459,
    "end": 3460
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3461,
    "end": 3463
  },
  {
    "type": "Identifier",
    "value": "R14",
    "start": 3464,
    "end": 3467
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3467,
    "end": 3468
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3468,
    "end": 3469
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3470,
    "end": 3474
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3474,
    "end": 3475
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3475,
    "end": 3479
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3479,
    "end": 3480
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3480,
    "end": 3481
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3481,
    "end": 3485
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3485,
    "end": 3486
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3487,
    "end": 3489
  },
  {
    "type": "Identifier",
    "value": "R14",
    "start": 3490,
    "end": 3493
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3493,
    "end": 3494
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3494,
    "end": 3500
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3501,
    "end": 3502
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3503,
    "end": 3508
  },
  {
    "type": "Identifier",
    "value": "R14",
    "start": 3509,
    "end": 3512
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3512,
    "end": 3513
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3513,
    "end": 3514
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3514,
    "end": 3515
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3516,
    "end": 3520
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3520,
    "end": 3521
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3521,
    "end": 3525
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3525,
    "end": 3526
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3526,
    "end": 3527
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3527,
    "end": 3531
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3531,
    "end": 3532
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3533,
    "end": 3535
  },
  {
    "type": "Identifier",
    "value": "R15",
    "start": 3536,
    "end": 3539
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3539,
    "end": 3540
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3540,
    "end": 3541
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3542,
    "end": 3546
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3546,
    "end": 3547
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3547,
    "end": 3551
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3551,
    "end": 3552
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3552,
    "end": 3553
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3553,
    "end": 3557
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3557,
    "end": 3558
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3559,
    "end": 3561
  },
  {
    "type": "Identifier",
    "value": "R15",
    "start": 3562,
    "end": 3565
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3565,
    "end": 3566
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3566,
    "end": 3572
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3573,
    "end": 3574
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3575,
    "end": 3580
  },
  {
    "type": "Identifier",
    "value": "R15",
    "start": 3581,
    "end": 3584
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3584,
    "end": 3585
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3585,
    "end": 3586
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3586,
    "end": 3587
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3588,
    "end": 3592
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3592,
    "end": 3593
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3593,
    "end": 3597
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3597,
    "end": 3598
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3598,
    "end": 3599
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3599,
    "end": 3603
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3603,
    "end": 3604
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3605,
    "end": 3607
  },
  {
    "type": "Identifier",
    "value": "R16",
    "start": 3608,
    "end": 3611
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3611,
    "end": 3612
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3612,
    "end": 3613
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3614,
    "end": 3618
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3618,
    "end": 3619
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3619,
    "end": 3623
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3623,
    "end": 3624
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3624,
    "end": 3625
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3625,
    "end": 3629
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3629,
    "end": 3630
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3631,
    "end": 3633
  },
  {
    "type": "Identifier",
    "value": "R16",
    "start": 3634,
    "end": 3637
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3637,
    "end": 3638
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3638,
    "end": 3644
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3645,
    "end": 3646
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3647,
    "end": 3652
  },
  {
    "type": "Identifier",
    "value": "R16",
    "start": 3653,
    "end": 3656
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3656,
    "end": 3657
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3657,
    "end": 3658
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3658,
    "end": 3659
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3660,
    "end": 3664
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3664,
    "end": 3665
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3665,
    "end": 3669
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3669,
    "end": 3670
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3670,
    "end": 3671
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3671,
    "end": 3675
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3675,
    "end": 3676
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3677,
    "end": 3679
  },
  {
    "type": "Identifier",
    "value": "R17",
    "start": 3680,
    "end": 3683
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3683,
    "end": 3684
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3684,
    "end": 3685
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3686,
    "end": 3690
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3690,
    "end": 3691
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3691,
    "end": 3695
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3695,
    "end": 3696
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3696,
    "end": 3697
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3697,
    "end": 3701
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3701,
    "end": 3702
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3703,
    "end": 3705
  },
  {
    "type": "Identifier",
    "value": "R17",
    "start": 3706,
    "end": 3709
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3709,
    "end": 3710
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3710,
    "end": 3716
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3717,
    "end": 3718
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3719,
    "end": 3724
  },
  {
    "type": "Identifier",
    "value": "R17",
    "start": 3725,
    "end": 3728
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3728,
    "end": 3729
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3729,
    "end": 3730
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3730,
    "end": 3731
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3732,
    "end": 3736
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3736,
    "end": 3737
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3737,
    "end": 3741
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3741,
    "end": 3742
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3742,
    "end": 3743
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3743,
    "end": 3747
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3747,
    "end": 3748
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3749,
    "end": 3751
  },
  {
    "type": "Identifier",
    "value": "R18",
    "start": 3752,
    "end": 3755
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3755,
    "end": 3756
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3756,
    "end": 3757
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3758,
    "end": 3762
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3762,
    "end": 3763
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3763,
    "end": 3767
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3767,
    "end": 3768
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3768,
    "end": 3769
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3769,
    "end": 3773
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3773,
    "end": 3774
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3775,
    "end": 3777
  },
  {
    "type": "Identifier",
    "value": "R18",
    "start": 3778,
    "end": 3781
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3781,
    "end": 3782
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3782,
    "end": 3788
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3789,
    "end": 3790
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3791,
    "end": 3796
  },
  {
    "type": "Identifier",
    "value": "R18",
    "start": 3797,
    "end": 3800
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3800,
    "end": 3801
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3801,
    "end": 3802
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3802,
    "end": 3803
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3804,
    "end": 3808
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3808,
    "end": 3809
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3809,
    "end": 3813
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3813,
    "end": 3814
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3814,
    "end": 3815
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3815,
    "end": 3819
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3819,
    "end": 3820
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3821,
    "end": 3823
  },
  {
    "type": "Identifier",
    "value": "R19",
    "start": 3824,
    "end": 3827
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3827,
    "end": 3828
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3828,
    "end": 3829
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3830,
    "end": 3834
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3834,
    "end": 3835
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3835,
    "end": 3839
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3839,
    "end": 3840
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3840,
    "end": 3841
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3841,
    "end": 3845
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3845,
    "end": 3846
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3847,
    "end": 3849
  },
  {
    "type": "Identifier",
    "value": "R19",
    "start": 3850,
    "end": 3853
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3853,
    "end": 3854
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3854,
    "end": 3860
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3861,
    "end": 3862
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3863,
    "end": 3868
  },
  {
    "type": "Identifier",
    "value": "R19",
    "start": 3869,
    "end": 3872
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3872,
    "end": 3873
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3873,
    "end": 3874
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3874,
    "end": 3875
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3876,
    "end": 3880
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3880,
    "end": 3881
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3881,
    "end": 3885
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3885,
    "end": 3886
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3886,
    "end": 3887
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3887,
    "end": 3891
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3891,
    "end": 3892
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3893,
    "end": 3895
  },
  {
    "type": "Identifier",
    "value": "R20",
    "start": 3896,
    "end": 3899
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3899,
    "end": 3900
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3900,
    "end": 3901
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3902,
    "end": 3906
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3906,
    "end": 3907
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3907,
    "end": 3911
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3911,
    "end": 3912
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3912,
    "end": 3913
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3913,
    "end": 3917
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3917,
    "end": 3918
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3919,
    "end": 3921
  },
  {
    "type": "Identifier",
    "value": "R20",
    "start": 3922,
    "end": 3925
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3925,
    "end": 3926
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3926,
    "end": 3932
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 3933,
    "end": 3934
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 3935,
    "end": 3940
  },
  {
    "type": "Identifier",
    "value": "R20",
    "start": 3941,
    "end": 3944
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 3944,
    "end": 3945
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3945,
    "end": 3946
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3946,
    "end": 3947
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3948,
    "end": 3952
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3952,
    "end": 3953
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3953,
    "end": 3957
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3957,
    "end": 3958
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3958,
    "end": 3959
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3959,
    "end": 3963
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3963,
    "end": 3964
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3965,
    "end": 3967
  },
  {
    "type": "Identifier",
    "value": "R21",
    "start": 3968,
    "end": 3971
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3971,
    "end": 3972
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3972,
    "end": 3973
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 3974,
    "end": 3978
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3978,
    "end": 3979
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 3979,
    "end": 3983
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3983,
    "end": 3984
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3984,
    "end": 3985
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3985,
    "end": 3989
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3989,
    "end": 3990
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 3991,
    "end": 3993
  },
  {
    "type": "Identifier",
    "value": "R21",
    "start": 3994,
    "end": 3997
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 3997,
    "end": 3998
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 3998,
    "end": 4004
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4005,
    "end": 4006
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4007,
    "end": 4012
  },
  {
    "type": "Identifier",
    "value": "R21",
    "start": 4013,
    "end": 4016
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4016,
    "end": 4017
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4017,
    "end": 4018
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4018,
    "end": 4019
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4020,
    "end": 4024
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4024,
    "end": 4025
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4025,
    "end": 4029
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4029,
    "end": 4030
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4030,
    "end": 4031
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4031,
    "end": 4035
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4035,
    "end": 4036
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4037,
    "end": 4039
  },
  {
    "type": "Identifier",
    "value": "R22",
    "start": 4040,
    "end": 4043
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4043,
    "end": 4044
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4044,
    "end": 4045
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4046,
    "end": 4050
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4050,
    "end": 4051
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4051,
    "end": 4055
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4055,
    "end": 4056
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4056,
    "end": 4057
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4057,
    "end": 4061
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4061,
    "end": 4062
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4063,
    "end": 4065
  },
  {
    "type": "Identifier",
    "value": "R23",
    "start": 4066,
    "end": 4069
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4069,
    "end": 4070
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4070,
    "end": 4071
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4072,
    "end": 4076
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4076,
    "end": 4077
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4077,
    "end": 4081
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4081,
    "end": 4082
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4082,
    "end": 4083
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4083,
    "end": 4087
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4087,
    "end": 4088
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4089,
    "end": 4091
  },
  {
    "type": "Identifier",
    "value": "R23",
    "start": 4092,
    "end": 4095
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4095,
    "end": 4096
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4096,
    "end": 4102
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4103,
    "end": 4104
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4105,
    "end": 4110
  },
  {
    "type": "Identifier",
    "value": "R23",
    "start": 4111,
    "end": 4114
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4114,
    "end": 4115
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4115,
    "end": 4116
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4116,
    "end": 4117
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4118,
    "end": 4122
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4122,
    "end": 4123
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4123,
    "end": 4127
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4127,
    "end": 4128
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4128,
    "end": 4129
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4129,
    "end": 4133
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4133,
    "end": 4134
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4135,
    "end": 4137
  },
  {
    "type": "Identifier",
    "value": "R24",
    "start": 4138,
    "end": 4141
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4141,
    "end": 4142
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4142,
    "end": 4143
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4144,
    "end": 4148
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4148,
    "end": 4149
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4149,
    "end": 4153
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4153,
    "end": 4154
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4154,
    "end": 4155
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4155,
    "end": 4159
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4159,
    "end": 4160
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4161,
    "end": 4163
  },
  {
    "type": "Identifier",
    "value": "R24",
    "start": 4164,
    "end": 4167
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4167,
    "end": 4168
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4168,
    "end": 4174
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4175,
    "end": 4176
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4177,
    "end": 4182
  },
  {
    "type": "Identifier",
    "value": "R24",
    "start": 4183,
    "end": 4186
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4186,
    "end": 4187
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4187,
    "end": 4188
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4188,
    "end": 4189
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4190,
    "end": 4194
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4194,
    "end": 4195
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4195,
    "end": 4199
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4199,
    "end": 4200
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4200,
    "end": 4201
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4201,
    "end": 4205
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4205,
    "end": 4206
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4207,
    "end": 4209
  },
  {
    "type": "Identifier",
    "value": "R25",
    "start": 4210,
    "end": 4213
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4213,
    "end": 4214
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4214,
    "end": 4215
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4216,
    "end": 4220
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4220,
    "end": 4221
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4221,
    "end": 4225
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4225,
    "end": 4226
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4226,
    "end": 4227
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4227,
    "end": 4231
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4231,
    "end": 4232
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4233,
    "end": 4235
  },
  {
    "type": "Identifier",
    "value": "R25",
    "start": 4236,
    "end": 4239
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4239,
    "end": 4240
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4240,
    "end": 4246
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4247,
    "end": 4248
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4249,
    "end": 4254
  },
  {
    "type": "Identifier",
    "value": "R25",
    "start": 4255,
    "end": 4258
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4258,
    "end": 4259
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4259,
    "end": 4260
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4260,
    "end": 4261
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4262,
    "end": 4266
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4266,
    "end": 4267
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4267,
    "end": 4271
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4271,
    "end": 4272
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4272,
    "end": 4273
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4273,
    "end": 4277
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4277,
    "end": 4278
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4279,
    "end": 4281
  },
  {
    "type": "Identifier",
    "value": "R26",
    "start": 4282,
    "end": 4285
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4285,
    "end": 4286
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4286,
    "end": 4287
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4288,
    "end": 4292
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4292,
    "end": 4293
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4293,
    "end": 4297
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4297,
    "end": 4298
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4298,
    "end": 4299
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4299,
    "end": 4303
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4303,
    "end": 4304
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4305,
    "end": 4307
  },
  {
    "type": "Identifier",
    "value": "R26",
    "start": 4308,
    "end": 4311
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4311,
    "end": 4312
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4312,
    "end": 4318
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4319,
    "end": 4320
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4321,
    "end": 4326
  },
  {
    "type": "Identifier",
    "value": "R26",
    "start": 4327,
    "end": 4330
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4330,
    "end": 4331
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4331,
    "end": 4332
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4332,
    "end": 4333
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4334,
    "end": 4338
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4338,
    "end": 4339
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4339,
    "end": 4343
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4343,
    "end": 4344
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4344,
    "end": 4345
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4345,
    "end": 4349
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4349,
    "end": 4350
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4351,
    "end": 4353
  },
  {
    "type": "Identifier",
    "value": "R27",
    "start": 4354,
    "end": 4357
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4357,
    "end": 4358
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4358,
    "end": 4359
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4360,
    "end": 4364
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4364,
    "end": 4365
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4365,
    "end": 4369
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4369,
    "end": 4370
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4370,
    "end": 4371
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4371,
    "end": 4375
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4375,
    "end": 4376
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4377,
    "end": 4379
  },
  {
    "type": "Identifier",
    "value": "R27",
    "start": 4380,
    "end": 4383
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4383,
    "end": 4384
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4384,
    "end": 4390
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4391,
    "end": 4392
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4393,
    "end": 4398
  },
  {
    "type": "Identifier",
    "value": "R27",
    "start": 4399,
    "end": 4402
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4402,
    "end": 4403
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4403,
    "end": 4404
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4404,
    "end": 4405
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4406,
    "end": 4410
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4410,
    "end": 4411
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4411,
    "end": 4415
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4415,
    "end": 4416
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4416,
    "end": 4417
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4417,
    "end": 4421
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4421,
    "end": 4422
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4423,
    "end": 4425
  },
  {
    "type": "Identifier",
    "value": "R28",
    "start": 4426,
    "end": 4429
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4429,
    "end": 4430
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4430,
    "end": 4431
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4432,
    "end": 4436
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4436,
    "end": 4437
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4437,
    "end": 4441
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4441,
    "end": 4442
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4442,
    "end": 4443
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4443,
    "end": 4447
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4447,
    "end": 4448
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4449,
    "end": 4451
  },
  {
    "type": "Identifier",
    "value": "R28",
    "start": 4452,
    "end": 4455
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4455,
    "end": 4456
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4456,
    "end": 4462
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4463,
    "end": 4464
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4465,
    "end": 4470
  },
  {
    "type": "Identifier",
    "value": "R28",
    "start": 4471,
    "end": 4474
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4474,
    "end": 4475
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4475,
    "end": 4476
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4476,
    "end": 4477
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4478,
    "end": 4482
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4482,
    "end": 4483
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4483,
    "end": 4487
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4487,
    "end": 4488
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4488,
    "end": 4489
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4489,
    "end": 4493
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4493,
    "end": 4494
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4495,
    "end": 4497
  },
  {
    "type": "Identifier",
    "value": "R29",
    "start": 4498,
    "end": 4501
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4501,
    "end": 4502
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4502,
    "end": 4503
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4504,
    "end": 4508
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4508,
    "end": 4509
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4509,
    "end": 4513
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4513,
    "end": 4514
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4514,
    "end": 4515
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4515,
    "end": 4519
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4519,
    "end": 4520
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4521,
    "end": 4523
  },
  {
    "type": "Identifier",
    "value": "R29",
    "start": 4524,
    "end": 4527
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4527,
    "end": 4528
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4528,
    "end": 4534
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4535,
    "end": 4536
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4537,
    "end": 4542
  },
  {
    "type": "Identifier",
    "value": "R29",
    "start": 4543,
    "end": 4546
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4546,
    "end": 4547
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4547,
    "end": 4548
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4548,
    "end": 4549
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4550,
    "end": 4554
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4554,
    "end": 4555
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4555,
    "end": 4559
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4559,
    "end": 4560
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4560,
    "end": 4561
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4561,
    "end": 4565
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4565,
    "end": 4566
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4567,
    "end": 4569
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4570,
    "end": 4576
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4576,
    "end": 4577
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 4577,
    "end": 4580
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4580,
    "end": 4581
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4581,
    "end": 4582
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4582,
    "end": 4583
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4584,
    "end": 4588
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4588,
    "end": 4589
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4589,
    "end": 4593
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4593,
    "end": 4594
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4594,
    "end": 4595
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4595,
    "end": 4599
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4599,
    "end": 4600
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4601,
    "end": 4603
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4604,
    "end": 4610
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4610,
    "end": 4611
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 4611,
    "end": 4614
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4614,
    "end": 4615
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4615,
    "end": 4616
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4616,
    "end": 4622
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4623,
    "end": 4624
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4625,
    "end": 4630
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4631,
    "end": 4637
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4637,
    "end": 4638
  },
  {
    "type": "String",
    "value": "'a'",
    "start": 4638,
    "end": 4641
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4641,
    "end": 4642
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4642,
    "end": 4643
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4643,
    "end": 4644
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4644,
    "end": 4645
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4646,
    "end": 4650
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4650,
    "end": 4651
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4651,
    "end": 4655
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4655,
    "end": 4656
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4656,
    "end": 4657
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4657,
    "end": 4661
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4661,
    "end": 4662
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4663,
    "end": 4665
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4666,
    "end": 4672
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4672,
    "end": 4673
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 4673,
    "end": 4676
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4676,
    "end": 4677
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4677,
    "end": 4678
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4678,
    "end": 4679
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4680,
    "end": 4684
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4684,
    "end": 4685
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4685,
    "end": 4689
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4689,
    "end": 4690
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4690,
    "end": 4691
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4691,
    "end": 4695
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4695,
    "end": 4696
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4697,
    "end": 4699
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4700,
    "end": 4706
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4706,
    "end": 4707
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 4707,
    "end": 4710
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4710,
    "end": 4711
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4711,
    "end": 4712
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4712,
    "end": 4718
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4719,
    "end": 4720
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4721,
    "end": 4726
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4727,
    "end": 4733
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4733,
    "end": 4734
  },
  {
    "type": "String",
    "value": "'x'",
    "start": 4734,
    "end": 4737
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4737,
    "end": 4738
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4738,
    "end": 4739
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4739,
    "end": 4740
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4740,
    "end": 4741
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4742,
    "end": 4746
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4746,
    "end": 4747
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4747,
    "end": 4751
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4751,
    "end": 4752
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4752,
    "end": 4753
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4753,
    "end": 4757
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4757,
    "end": 4758
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4759,
    "end": 4761
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4762,
    "end": 4768
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4768,
    "end": 4769
  },
  {
    "type": "String",
    "value": "'opt'",
    "start": 4769,
    "end": 4774
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4774,
    "end": 4775
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4775,
    "end": 4776
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4776,
    "end": 4777
  },
  {
    "type": "Identifier",
    "value": "show",
    "start": 4778,
    "end": 4782
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 4782,
    "end": 4783
  },
  {
    "type": "Identifier",
    "value": "Nope",
    "start": 4783,
    "end": 4787
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 4787,
    "end": 4788
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 4788,
    "end": 4789
  },
  {
    "type": "Null",
    "value": "null",
    "start": 4789,
    "end": 4793
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 4793,
    "end": 4794
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 4795,
    "end": 4797
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4798,
    "end": 4804
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4804,
    "end": 4805
  },
  {
    "type": "String",
    "value": "'opt'",
    "start": 4805,
    "end": 4810
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4810,
    "end": 4811
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4811,
    "end": 4812
  },
  {
    "type": "String",
    "value": "'kind'",
    "start": 4812,
    "end": 4818
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 4819,
    "end": 4820
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 4821,
    "end": 4826
  },
  {
    "type": "Identifier",
    "value": "ByKind",
    "start": 4827,
    "end": 4833
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 4833,
    "end": 4834
  },
  {
    "type": "String",
    "value": "'opt'",
    "start": 4834,
    "end": 4839
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4839,
    "end": 4840
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 4840,
    "end": 4841
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 4841,
    "end": 4842
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 4842,
    "end": 4843
  }
]
```
