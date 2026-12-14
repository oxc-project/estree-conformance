__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Nested",
        "optional": false,
        "typeAnnotation": null,
        "start": 5,
        "end": 11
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
              "start": 12,
              "end": 13
            },
            "constraint": {
              "type": "TSTypeOperator",
              "operator": "readonly",
              "typeAnnotation": {
                "type": "TSArrayType",
                "elementType": {
                  "type": "TSUnknownKeyword",
                  "start": 31,
                  "end": 38
                },
                "start": 31,
                "end": 40
              },
              "start": 22,
              "end": 40
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 12,
            "end": 40
          }
        ],
        "start": 11,
        "end": 41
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
              "name": "first",
              "optional": false,
              "typeAnnotation": null,
              "start": 48,
              "end": 53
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
                    "start": 55,
                    "end": 56
                  },
                  "typeArguments": null,
                  "start": 55,
                  "end": 56
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": 0,
                    "raw": "0",
                    "start": 57,
                    "end": 58
                  },
                  "start": 57,
                  "end": 58
                },
                "start": 55,
                "end": 59
              },
              "start": 53,
              "end": 59
            },
            "accessibility": null,
            "static": false,
            "start": 48,
            "end": 60
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "second",
              "optional": false,
              "typeAnnotation": null,
              "start": 63,
              "end": 69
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
                    "start": 71,
                    "end": 72
                  },
                  "typeArguments": null,
                  "start": 71,
                  "end": 72
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": 1,
                    "raw": "1",
                    "start": 73,
                    "end": 74
                  },
                  "start": 73,
                  "end": 74
                },
                "start": 71,
                "end": 75
              },
              "start": 69,
              "end": 75
            },
            "accessibility": null,
            "static": false,
            "start": 63,
            "end": 76
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "len",
              "optional": false,
              "typeAnnotation": null,
              "start": 79,
              "end": 82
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
                    "start": 84,
                    "end": 85
                  },
                  "typeArguments": null,
                  "start": 84,
                  "end": 85
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "length",
                    "raw": "\"length\"",
                    "start": 86,
                    "end": 94
                  },
                  "start": 86,
                  "end": 94
                },
                "start": 84,
                "end": 95
              },
              "start": 82,
              "end": 95
            },
            "accessibility": null,
            "static": false,
            "start": 79,
            "end": 96
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "third",
              "optional": false,
              "typeAnnotation": null,
              "start": 99,
              "end": 104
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
                    "start": 106,
                    "end": 107
                  },
                  "typeArguments": null,
                  "start": 106,
                  "end": 107
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": 2,
                    "raw": "2",
                    "start": 108,
                    "end": 109
                  },
                  "start": 108,
                  "end": 109
                },
                "start": 106,
                "end": 110
              },
              "start": 104,
              "end": 110
            },
            "accessibility": null,
            "static": false,
            "start": 99,
            "end": 111
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "str1",
              "optional": false,
              "typeAnnotation": null,
              "start": 114,
              "end": 118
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
                    "start": 120,
                    "end": 121
                  },
                  "typeArguments": null,
                  "start": 120,
                  "end": 121
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "1",
                    "raw": "\"1\"",
                    "start": 122,
                    "end": 125
                  },
                  "start": 122,
                  "end": 125
                },
                "start": 120,
                "end": 126
              },
              "start": 118,
              "end": 126
            },
            "accessibility": null,
            "static": false,
            "start": 114,
            "end": 127
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "padded",
              "optional": false,
              "typeAnnotation": null,
              "start": 130,
              "end": 136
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
                    "start": 138,
                    "end": 139
                  },
                  "typeArguments": null,
                  "start": 138,
                  "end": 139
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "01",
                    "raw": "\"01\"",
                    "start": 140,
                    "end": 144
                  },
                  "start": 140,
                  "end": 144
                },
                "start": 138,
                "end": 145
              },
              "start": 136,
              "end": 145
            },
            "accessibility": null,
            "static": false,
            "start": 130,
            "end": 146
          }
        ],
        "start": 44,
        "end": 148
      },
      "declare": false,
      "start": 0,
      "end": 149
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Get",
        "optional": false,
        "typeAnnotation": null,
        "start": 156,
        "end": 159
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
              "start": 160,
              "end": 161
            },
            "constraint": {
              "type": "TSTypeOperator",
              "operator": "readonly",
              "typeAnnotation": {
                "type": "TSArrayType",
                "elementType": {
                  "type": "TSUnknownKeyword",
                  "start": 179,
                  "end": 186
                },
                "start": 179,
                "end": 188
              },
              "start": 170,
              "end": 188
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 160,
            "end": 188
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 190,
              "end": 191
            },
            "constraint": {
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
                  "start": 206,
                  "end": 207
                },
                "typeArguments": null,
                "start": 206,
                "end": 207
              },
              "start": 200,
              "end": 207
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 190,
            "end": 207
          }
        ],
        "start": 159,
        "end": 208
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
              "name": "v",
              "optional": false,
              "typeAnnotation": null,
              "start": 213,
              "end": 214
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
                    "start": 216,
                    "end": 217
                  },
                  "typeArguments": null,
                  "start": 216,
                  "end": 217
                },
                "indexType": {
                  "type": "TSIntersectionType",
                  "types": [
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
                          "start": 224,
                          "end": 225
                        },
                        "typeArguments": null,
                        "start": 224,
                        "end": 225
                      },
                      "start": 218,
                      "end": 225
                    },
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "K",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 228,
                        "end": 229
                      },
                      "typeArguments": null,
                      "start": 228,
                      "end": 229
                    }
                  ],
                  "start": 218,
                  "end": 229
                },
                "start": 216,
                "end": 230
              },
              "start": 214,
              "end": 230
            },
            "accessibility": null,
            "static": false,
            "start": 213,
            "end": 230
          }
        ],
        "start": 211,
        "end": 232
      },
      "declare": false,
      "start": 151,
      "end": 233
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
            "name": "fixed",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Nested",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 256,
                  "end": 262
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 264,
                          "end": 270
                        },
                        {
                          "type": "TSNumberKeyword",
                          "start": 272,
                          "end": 278
                        }
                      ],
                      "start": 263,
                      "end": 279
                    }
                  ],
                  "start": 262,
                  "end": 280
                },
                "start": 256,
                "end": 280
              },
              "start": 254,
              "end": 280
            },
            "start": 249,
            "end": 280
          },
          "init": null,
          "definite": false,
          "start": 249,
          "end": 280
        }
      ],
      "declare": true,
      "start": 235,
      "end": 281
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
                "type": "TSNumberKeyword",
                "start": 291,
                "end": 297
              },
              "start": 289,
              "end": 297
            },
            "start": 288,
            "end": 297
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "fixed",
              "optional": false,
              "typeAnnotation": null,
              "start": 300,
              "end": 305
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "first",
              "optional": false,
              "typeAnnotation": null,
              "start": 306,
              "end": 311
            },
            "optional": false,
            "computed": false,
            "start": 300,
            "end": 311
          },
          "definite": false,
          "start": 288,
          "end": 311
        }
      ],
      "declare": false,
      "start": 282,
      "end": 312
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
                "type": "TSStringKeyword",
                "start": 322,
                "end": 328
              },
              "start": 320,
              "end": 328
            },
            "start": 319,
            "end": 328
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "fixed",
              "optional": false,
              "typeAnnotation": null,
              "start": 331,
              "end": 336
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "second",
              "optional": false,
              "typeAnnotation": null,
              "start": 337,
              "end": 343
            },
            "optional": false,
            "computed": false,
            "start": 331,
            "end": 343
          },
          "definite": false,
          "start": 319,
          "end": 343
        }
      ],
      "declare": false,
      "start": 313,
      "end": 344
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
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 3,
                  "raw": "3",
                  "start": 354,
                  "end": 355
                },
                "start": 354,
                "end": 355
              },
              "start": 352,
              "end": 355
            },
            "start": 351,
            "end": 355
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "fixed",
              "optional": false,
              "typeAnnotation": null,
              "start": 358,
              "end": 363
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "len",
              "optional": false,
              "typeAnnotation": null,
              "start": 364,
              "end": 367
            },
            "optional": false,
            "computed": false,
            "start": 358,
            "end": 367
          },
          "definite": false,
          "start": 351,
          "end": 367
        }
      ],
      "declare": false,
      "start": 345,
      "end": 368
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
            "name": "d",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNeverKeyword",
                "start": 378,
                "end": 383
              },
              "start": 376,
              "end": 383
            },
            "start": 375,
            "end": 383
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "fixed",
              "optional": false,
              "typeAnnotation": null,
              "start": 386,
              "end": 391
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "third",
              "optional": false,
              "typeAnnotation": null,
              "start": 392,
              "end": 397
            },
            "optional": false,
            "computed": false,
            "start": 386,
            "end": 397
          },
          "definite": false,
          "start": 375,
          "end": 397
        }
      ],
      "declare": false,
      "start": 369,
      "end": 398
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
            "name": "e",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSStringKeyword",
                "start": 408,
                "end": 414
              },
              "start": 406,
              "end": 414
            },
            "start": 405,
            "end": 414
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "fixed",
              "optional": false,
              "typeAnnotation": null,
              "start": 417,
              "end": 422
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "str1",
              "optional": false,
              "typeAnnotation": null,
              "start": 423,
              "end": 427
            },
            "optional": false,
            "computed": false,
            "start": 417,
            "end": 427
          },
          "definite": false,
          "start": 405,
          "end": 427
        }
      ],
      "declare": false,
      "start": 399,
      "end": 428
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
            "name": "f",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNeverKeyword",
                "start": 438,
                "end": 443
              },
              "start": 436,
              "end": 443
            },
            "start": 435,
            "end": 443
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "fixed",
              "optional": false,
              "typeAnnotation": null,
              "start": 446,
              "end": 451
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "padded",
              "optional": false,
              "typeAnnotation": null,
              "start": 452,
              "end": 458
            },
            "optional": false,
            "computed": false,
            "start": 446,
            "end": 458
          },
          "definite": false,
          "start": 435,
          "end": 458
        }
      ],
      "declare": false,
      "start": 429,
      "end": 459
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
            "name": "g0",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Get",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 479,
                  "end": 482
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 484,
                          "end": 490
                        },
                        {
                          "type": "TSNumberKeyword",
                          "start": 492,
                          "end": 498
                        }
                      ],
                      "start": 483,
                      "end": 499
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "0",
                        "raw": "\"0\"",
                        "start": 501,
                        "end": 504
                      },
                      "start": 501,
                      "end": 504
                    }
                  ],
                  "start": 482,
                  "end": 505
                },
                "start": 479,
                "end": 505
              },
              "start": 477,
              "end": 505
            },
            "start": 475,
            "end": 505
          },
          "init": null,
          "definite": false,
          "start": 475,
          "end": 505
        }
      ],
      "declare": true,
      "start": 461,
      "end": 506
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
            "name": "g1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Get",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 525,
                  "end": 528
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 530,
                          "end": 536
                        },
                        {
                          "type": "TSNumberKeyword",
                          "start": 538,
                          "end": 544
                        }
                      ],
                      "start": 529,
                      "end": 545
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 1,
                        "raw": "1",
                        "start": 547,
                        "end": 548
                      },
                      "start": 547,
                      "end": 548
                    }
                  ],
                  "start": 528,
                  "end": 549
                },
                "start": 525,
                "end": 549
              },
              "start": 523,
              "end": 549
            },
            "start": 521,
            "end": 549
          },
          "init": null,
          "definite": false,
          "start": 521,
          "end": 549
        }
      ],
      "declare": true,
      "start": 507,
      "end": 550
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
            "name": "gl",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Get",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 569,
                  "end": 572
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 574,
                          "end": 580
                        },
                        {
                          "type": "TSNumberKeyword",
                          "start": 582,
                          "end": 588
                        }
                      ],
                      "start": 573,
                      "end": 589
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "length",
                        "raw": "\"length\"",
                        "start": 591,
                        "end": 599
                      },
                      "start": 591,
                      "end": 599
                    }
                  ],
                  "start": 572,
                  "end": 600
                },
                "start": 569,
                "end": 600
              },
              "start": 567,
              "end": 600
            },
            "start": 565,
            "end": 600
          },
          "init": null,
          "definite": false,
          "start": 565,
          "end": 600
        }
      ],
      "declare": true,
      "start": 551,
      "end": 601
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
            "name": "g",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNumberKeyword",
                "start": 611,
                "end": 617
              },
              "start": 609,
              "end": 617
            },
            "start": 608,
            "end": 617
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "g0",
              "optional": false,
              "typeAnnotation": null,
              "start": 620,
              "end": 622
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "v",
              "optional": false,
              "typeAnnotation": null,
              "start": 623,
              "end": 624
            },
            "optional": false,
            "computed": false,
            "start": 620,
            "end": 624
          },
          "definite": false,
          "start": 608,
          "end": 624
        }
      ],
      "declare": false,
      "start": 602,
      "end": 625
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
            "name": "h",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSStringKeyword",
                "start": 635,
                "end": 641
              },
              "start": 633,
              "end": 641
            },
            "start": 632,
            "end": 641
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "g1",
              "optional": false,
              "typeAnnotation": null,
              "start": 644,
              "end": 646
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "v",
              "optional": false,
              "typeAnnotation": null,
              "start": 647,
              "end": 648
            },
            "optional": false,
            "computed": false,
            "start": 644,
            "end": 648
          },
          "definite": false,
          "start": 632,
          "end": 648
        }
      ],
      "declare": false,
      "start": 626,
      "end": 649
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
            "name": "i",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 3,
                  "raw": "3",
                  "start": 659,
                  "end": 660
                },
                "start": 659,
                "end": 660
              },
              "start": 657,
              "end": 660
            },
            "start": 656,
            "end": 660
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "gl",
              "optional": false,
              "typeAnnotation": null,
              "start": 663,
              "end": 665
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "v",
              "optional": false,
              "typeAnnotation": null,
              "start": 666,
              "end": 667
            },
            "optional": false,
            "computed": false,
            "start": 663,
            "end": 667
          },
          "definite": false,
          "start": 656,
          "end": 667
        }
      ],
      "declare": false,
      "start": 650,
      "end": 668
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
            "name": "opt",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Nested",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 689,
                  "end": 695
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 697,
                          "end": 703
                        },
                        {
                          "type": "TSOptionalType",
                          "typeAnnotation": {
                            "type": "TSNumberKeyword",
                            "start": 705,
                            "end": 711
                          },
                          "start": 705,
                          "end": 712
                        }
                      ],
                      "start": 696,
                      "end": 713
                    }
                  ],
                  "start": 695,
                  "end": 714
                },
                "start": 689,
                "end": 714
              },
              "start": 687,
              "end": 714
            },
            "start": 684,
            "end": 714
          },
          "init": null,
          "definite": false,
          "start": 684,
          "end": 714
        }
      ],
      "declare": true,
      "start": 670,
      "end": 715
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
            "name": "j",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNumberKeyword",
                "start": 725,
                "end": 731
              },
              "start": 723,
              "end": 731
            },
            "start": 722,
            "end": 731
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "opt",
              "optional": false,
              "typeAnnotation": null,
              "start": 734,
              "end": 737
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "second",
              "optional": false,
              "typeAnnotation": null,
              "start": 738,
              "end": 744
            },
            "optional": false,
            "computed": false,
            "start": 734,
            "end": 744
          },
          "definite": false,
          "start": 722,
          "end": 744
        }
      ],
      "declare": false,
      "start": 716,
      "end": 745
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
            "name": "k",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 3,
                  "raw": "3",
                  "start": 755,
                  "end": 756
                },
                "start": 755,
                "end": 756
              },
              "start": 753,
              "end": 756
            },
            "start": 752,
            "end": 756
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "opt",
              "optional": false,
              "typeAnnotation": null,
              "start": 759,
              "end": 762
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "len",
              "optional": false,
              "typeAnnotation": null,
              "start": 763,
              "end": 766
            },
            "optional": false,
            "computed": false,
            "start": 759,
            "end": 766
          },
          "definite": false,
          "start": 752,
          "end": 766
        }
      ],
      "declare": false,
      "start": 746,
      "end": 767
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
            "name": "rest",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Nested",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 789,
                  "end": 795
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 797,
                          "end": 803
                        },
                        {
                          "type": "TSRestType",
                          "typeAnnotation": {
                            "type": "TSArrayType",
                            "elementType": {
                              "type": "TSNumberKeyword",
                              "start": 808,
                              "end": 814
                            },
                            "start": 808,
                            "end": 816
                          },
                          "start": 805,
                          "end": 816
                        }
                      ],
                      "start": 796,
                      "end": 817
                    }
                  ],
                  "start": 795,
                  "end": 818
                },
                "start": 789,
                "end": 818
              },
              "start": 787,
              "end": 818
            },
            "start": 783,
            "end": 818
          },
          "init": null,
          "definite": false,
          "start": 783,
          "end": 818
        }
      ],
      "declare": true,
      "start": 769,
      "end": 819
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
                "type": "TSStringKeyword",
                "start": 829,
                "end": 835
              },
              "start": 827,
              "end": 835
            },
            "start": 826,
            "end": 835
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "rest",
              "optional": false,
              "typeAnnotation": null,
              "start": 838,
              "end": 842
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "second",
              "optional": false,
              "typeAnnotation": null,
              "start": 843,
              "end": 849
            },
            "optional": false,
            "computed": false,
            "start": 838,
            "end": 849
          },
          "definite": false,
          "start": 826,
          "end": 849
        }
      ],
      "declare": false,
      "start": 820,
      "end": 850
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
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 3,
                  "raw": "3",
                  "start": 860,
                  "end": 861
                },
                "start": 860,
                "end": 861
              },
              "start": 858,
              "end": 861
            },
            "start": 857,
            "end": 861
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "rest",
              "optional": false,
              "typeAnnotation": null,
              "start": 864,
              "end": 868
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "len",
              "optional": false,
              "typeAnnotation": null,
              "start": 869,
              "end": 872
            },
            "optional": false,
            "computed": false,
            "start": 864,
            "end": 872
          },
          "definite": false,
          "start": 857,
          "end": 872
        }
      ],
      "declare": false,
      "start": 851,
      "end": 873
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
            "name": "ro",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Nested",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 893,
                  "end": 899
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeOperator",
                      "operator": "readonly",
                      "typeAnnotation": {
                        "type": "TSTupleType",
                        "elementTypes": [
                          {
                            "type": "TSBooleanKeyword",
                            "start": 910,
                            "end": 917
                          },
                          {
                            "type": "TSBigIntKeyword",
                            "start": 919,
                            "end": 925
                          }
                        ],
                        "start": 909,
                        "end": 926
                      },
                      "start": 900,
                      "end": 926
                    }
                  ],
                  "start": 899,
                  "end": 927
                },
                "start": 893,
                "end": 927
              },
              "start": 891,
              "end": 927
            },
            "start": 889,
            "end": 927
          },
          "init": null,
          "definite": false,
          "start": 889,
          "end": 927
        }
      ],
      "declare": true,
      "start": 875,
      "end": 928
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
                "type": "TSStringKeyword",
                "start": 938,
                "end": 944
              },
              "start": 936,
              "end": 944
            },
            "start": 935,
            "end": 944
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "ro",
              "optional": false,
              "typeAnnotation": null,
              "start": 947,
              "end": 949
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "second",
              "optional": false,
              "typeAnnotation": null,
              "start": 950,
              "end": 956
            },
            "optional": false,
            "computed": false,
            "start": 947,
            "end": 956
          },
          "definite": false,
          "start": 935,
          "end": 956
        }
      ],
      "declare": false,
      "start": 929,
      "end": 957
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
            "name": "o",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": 1,
                  "raw": "1",
                  "start": 967,
                  "end": 968
                },
                "start": 967,
                "end": 968
              },
              "start": 965,
              "end": 968
            },
            "start": 964,
            "end": 968
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "ro",
              "optional": false,
              "typeAnnotation": null,
              "start": 971,
              "end": 973
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "len",
              "optional": false,
              "typeAnnotation": null,
              "start": 974,
              "end": 977
            },
            "optional": false,
            "computed": false,
            "start": 971,
            "end": 977
          },
          "definite": false,
          "start": 964,
          "end": 977
        }
      ],
      "declare": false,
      "start": 958,
      "end": 978
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 978
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "type",
    "start": 0,
    "end": 4
  },
  {
    "type": "Identifier",
    "value": "Nested",
    "start": 5,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 11,
    "end": 12
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 12,
    "end": 13
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 14,
    "end": 21
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 22,
    "end": 30
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 31,
    "end": 38
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 38,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 39,
    "end": 40
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 40,
    "end": 41
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 42,
    "end": 43
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 44,
    "end": 45
  },
  {
    "type": "Identifier",
    "value": "first",
    "start": 48,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 53,
    "end": 54
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 55,
    "end": 56
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 56,
    "end": 57
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 57,
    "end": 58
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 58,
    "end": 59
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 59,
    "end": 60
  },
  {
    "type": "Identifier",
    "value": "second",
    "start": 63,
    "end": 69
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 69,
    "end": 70
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 71,
    "end": 72
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 72,
    "end": 73
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 73,
    "end": 74
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 74,
    "end": 75
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 75,
    "end": 76
  },
  {
    "type": "Identifier",
    "value": "len",
    "start": 79,
    "end": 82
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 82,
    "end": 83
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 84,
    "end": 85
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 85,
    "end": 86
  },
  {
    "type": "String",
    "value": "\"length\"",
    "start": 86,
    "end": 94
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 94,
    "end": 95
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 95,
    "end": 96
  },
  {
    "type": "Identifier",
    "value": "third",
    "start": 99,
    "end": 104
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 104,
    "end": 105
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 106,
    "end": 107
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 107,
    "end": 108
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 108,
    "end": 109
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 109,
    "end": 110
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 110,
    "end": 111
  },
  {
    "type": "Identifier",
    "value": "str1",
    "start": 114,
    "end": 118
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 118,
    "end": 119
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 120,
    "end": 121
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 121,
    "end": 122
  },
  {
    "type": "String",
    "value": "\"1\"",
    "start": 122,
    "end": 125
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 125,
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
    "value": "padded",
    "start": 130,
    "end": 136
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 136,
    "end": 137
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 138,
    "end": 139
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 139,
    "end": 140
  },
  {
    "type": "String",
    "value": "\"01\"",
    "start": 140,
    "end": 144
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 144,
    "end": 145
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 145,
    "end": 146
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 147,
    "end": 148
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 148,
    "end": 149
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 151,
    "end": 155
  },
  {
    "type": "Identifier",
    "value": "Get",
    "start": 156,
    "end": 159
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 159,
    "end": 160
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 160,
    "end": 161
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 162,
    "end": 169
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 170,
    "end": 178
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 179,
    "end": 186
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 186,
    "end": 187
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 187,
    "end": 188
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 188,
    "end": 189
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 190,
    "end": 191
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 192,
    "end": 199
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 200,
    "end": 205
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 206,
    "end": 207
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 207,
    "end": 208
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 209,
    "end": 210
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 211,
    "end": 212
  },
  {
    "type": "Identifier",
    "value": "v",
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
    "value": "T",
    "start": 216,
    "end": 217
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 217,
    "end": 218
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 218,
    "end": 223
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 224,
    "end": 225
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 226,
    "end": 227
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 228,
    "end": 229
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 229,
    "end": 230
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 231,
    "end": 232
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 232,
    "end": 233
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 235,
    "end": 242
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 243,
    "end": 248
  },
  {
    "type": "Identifier",
    "value": "fixed",
    "start": 249,
    "end": 254
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 254,
    "end": 255
  },
  {
    "type": "Identifier",
    "value": "Nested",
    "start": 256,
    "end": 262
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 262,
    "end": 263
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 263,
    "end": 264
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 264,
    "end": 270
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 270,
    "end": 271
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 272,
    "end": 278
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 278,
    "end": 279
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 279,
    "end": 280
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 280,
    "end": 281
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 282,
    "end": 287
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 288,
    "end": 289
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 289,
    "end": 290
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 291,
    "end": 297
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 298,
    "end": 299
  },
  {
    "type": "Identifier",
    "value": "fixed",
    "start": 300,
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
    "value": "first",
    "start": 306,
    "end": 311
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 311,
    "end": 312
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 313,
    "end": 318
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 319,
    "end": 320
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 320,
    "end": 321
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 322,
    "end": 328
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 329,
    "end": 330
  },
  {
    "type": "Identifier",
    "value": "fixed",
    "start": 331,
    "end": 336
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 336,
    "end": 337
  },
  {
    "type": "Identifier",
    "value": "second",
    "start": 337,
    "end": 343
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 343,
    "end": 344
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 345,
    "end": 350
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 351,
    "end": 352
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 352,
    "end": 353
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 354,
    "end": 355
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 356,
    "end": 357
  },
  {
    "type": "Identifier",
    "value": "fixed",
    "start": 358,
    "end": 363
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 363,
    "end": 364
  },
  {
    "type": "Identifier",
    "value": "len",
    "start": 364,
    "end": 367
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 367,
    "end": 368
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 369,
    "end": 374
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 375,
    "end": 376
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 376,
    "end": 377
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 378,
    "end": 383
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 384,
    "end": 385
  },
  {
    "type": "Identifier",
    "value": "fixed",
    "start": 386,
    "end": 391
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 391,
    "end": 392
  },
  {
    "type": "Identifier",
    "value": "third",
    "start": 392,
    "end": 397
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 397,
    "end": 398
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 399,
    "end": 404
  },
  {
    "type": "Identifier",
    "value": "e",
    "start": 405,
    "end": 406
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 406,
    "end": 407
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 408,
    "end": 414
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 415,
    "end": 416
  },
  {
    "type": "Identifier",
    "value": "fixed",
    "start": 417,
    "end": 422
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 422,
    "end": 423
  },
  {
    "type": "Identifier",
    "value": "str1",
    "start": 423,
    "end": 427
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 427,
    "end": 428
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 429,
    "end": 434
  },
  {
    "type": "Identifier",
    "value": "f",
    "start": 435,
    "end": 436
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 436,
    "end": 437
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 438,
    "end": 443
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 444,
    "end": 445
  },
  {
    "type": "Identifier",
    "value": "fixed",
    "start": 446,
    "end": 451
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 451,
    "end": 452
  },
  {
    "type": "Identifier",
    "value": "padded",
    "start": 452,
    "end": 458
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 458,
    "end": 459
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 461,
    "end": 468
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 469,
    "end": 474
  },
  {
    "type": "Identifier",
    "value": "g0",
    "start": 475,
    "end": 477
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 477,
    "end": 478
  },
  {
    "type": "Identifier",
    "value": "Get",
    "start": 479,
    "end": 482
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 482,
    "end": 483
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 483,
    "end": 484
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 484,
    "end": 490
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 490,
    "end": 491
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 492,
    "end": 498
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 498,
    "end": 499
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 499,
    "end": 500
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 501,
    "end": 504
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 504,
    "end": 505
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 505,
    "end": 506
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 507,
    "end": 514
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 515,
    "end": 520
  },
  {
    "type": "Identifier",
    "value": "g1",
    "start": 521,
    "end": 523
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 523,
    "end": 524
  },
  {
    "type": "Identifier",
    "value": "Get",
    "start": 525,
    "end": 528
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 528,
    "end": 529
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 529,
    "end": 530
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 530,
    "end": 536
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 536,
    "end": 537
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 538,
    "end": 544
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 544,
    "end": 545
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 545,
    "end": 546
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 547,
    "end": 548
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 548,
    "end": 549
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 549,
    "end": 550
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 551,
    "end": 558
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 559,
    "end": 564
  },
  {
    "type": "Identifier",
    "value": "gl",
    "start": 565,
    "end": 567
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 567,
    "end": 568
  },
  {
    "type": "Identifier",
    "value": "Get",
    "start": 569,
    "end": 572
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 572,
    "end": 573
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 573,
    "end": 574
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 574,
    "end": 580
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 580,
    "end": 581
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 582,
    "end": 588
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 588,
    "end": 589
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 589,
    "end": 590
  },
  {
    "type": "String",
    "value": "\"length\"",
    "start": 591,
    "end": 599
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 599,
    "end": 600
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 600,
    "end": 601
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 602,
    "end": 607
  },
  {
    "type": "Identifier",
    "value": "g",
    "start": 608,
    "end": 609
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 609,
    "end": 610
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 611,
    "end": 617
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 618,
    "end": 619
  },
  {
    "type": "Identifier",
    "value": "g0",
    "start": 620,
    "end": 622
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 622,
    "end": 623
  },
  {
    "type": "Identifier",
    "value": "v",
    "start": 623,
    "end": 624
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 624,
    "end": 625
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 626,
    "end": 631
  },
  {
    "type": "Identifier",
    "value": "h",
    "start": 632,
    "end": 633
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 633,
    "end": 634
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 635,
    "end": 641
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 642,
    "end": 643
  },
  {
    "type": "Identifier",
    "value": "g1",
    "start": 644,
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
    "value": "v",
    "start": 647,
    "end": 648
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 648,
    "end": 649
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 650,
    "end": 655
  },
  {
    "type": "Identifier",
    "value": "i",
    "start": 656,
    "end": 657
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 657,
    "end": 658
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 659,
    "end": 660
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 661,
    "end": 662
  },
  {
    "type": "Identifier",
    "value": "gl",
    "start": 663,
    "end": 665
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 665,
    "end": 666
  },
  {
    "type": "Identifier",
    "value": "v",
    "start": 666,
    "end": 667
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 667,
    "end": 668
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 670,
    "end": 677
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 678,
    "end": 683
  },
  {
    "type": "Identifier",
    "value": "opt",
    "start": 684,
    "end": 687
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 687,
    "end": 688
  },
  {
    "type": "Identifier",
    "value": "Nested",
    "start": 689,
    "end": 695
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 695,
    "end": 696
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 696,
    "end": 697
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 697,
    "end": 703
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 703,
    "end": 704
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 705,
    "end": 711
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 711,
    "end": 712
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 712,
    "end": 713
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 713,
    "end": 714
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 714,
    "end": 715
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 716,
    "end": 721
  },
  {
    "type": "Identifier",
    "value": "j",
    "start": 722,
    "end": 723
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 723,
    "end": 724
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 725,
    "end": 731
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 732,
    "end": 733
  },
  {
    "type": "Identifier",
    "value": "opt",
    "start": 734,
    "end": 737
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 737,
    "end": 738
  },
  {
    "type": "Identifier",
    "value": "second",
    "start": 738,
    "end": 744
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 744,
    "end": 745
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 746,
    "end": 751
  },
  {
    "type": "Identifier",
    "value": "k",
    "start": 752,
    "end": 753
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 753,
    "end": 754
  },
  {
    "type": "Numeric",
    "value": "3",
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
    "type": "Identifier",
    "value": "opt",
    "start": 759,
    "end": 762
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 762,
    "end": 763
  },
  {
    "type": "Identifier",
    "value": "len",
    "start": 763,
    "end": 766
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 766,
    "end": 767
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 769,
    "end": 776
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 777,
    "end": 782
  },
  {
    "type": "Identifier",
    "value": "rest",
    "start": 783,
    "end": 787
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 787,
    "end": 788
  },
  {
    "type": "Identifier",
    "value": "Nested",
    "start": 789,
    "end": 795
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 795,
    "end": 796
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 796,
    "end": 797
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 797,
    "end": 803
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 803,
    "end": 804
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 805,
    "end": 808
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 808,
    "end": 814
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 814,
    "end": 815
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 815,
    "end": 816
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 816,
    "end": 817
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 817,
    "end": 818
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 818,
    "end": 819
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 820,
    "end": 825
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 826,
    "end": 827
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 827,
    "end": 828
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 829,
    "end": 835
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 836,
    "end": 837
  },
  {
    "type": "Identifier",
    "value": "rest",
    "start": 838,
    "end": 842
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 842,
    "end": 843
  },
  {
    "type": "Identifier",
    "value": "second",
    "start": 843,
    "end": 849
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 849,
    "end": 850
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 851,
    "end": 856
  },
  {
    "type": "Identifier",
    "value": "m",
    "start": 857,
    "end": 858
  },
  {
    "type": "Punctuator",
    "value": ":",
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
    "value": "=",
    "start": 862,
    "end": 863
  },
  {
    "type": "Identifier",
    "value": "rest",
    "start": 864,
    "end": 868
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 868,
    "end": 869
  },
  {
    "type": "Identifier",
    "value": "len",
    "start": 869,
    "end": 872
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 872,
    "end": 873
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 875,
    "end": 882
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 883,
    "end": 888
  },
  {
    "type": "Identifier",
    "value": "ro",
    "start": 889,
    "end": 891
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 891,
    "end": 892
  },
  {
    "type": "Identifier",
    "value": "Nested",
    "start": 893,
    "end": 899
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 899,
    "end": 900
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 900,
    "end": 908
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 909,
    "end": 910
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 910,
    "end": 917
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 917,
    "end": 918
  },
  {
    "type": "Identifier",
    "value": "bigint",
    "start": 919,
    "end": 925
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 925,
    "end": 926
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 926,
    "end": 927
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 927,
    "end": 928
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 929,
    "end": 934
  },
  {
    "type": "Identifier",
    "value": "n",
    "start": 935,
    "end": 936
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 936,
    "end": 937
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 938,
    "end": 944
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 945,
    "end": 946
  },
  {
    "type": "Identifier",
    "value": "ro",
    "start": 947,
    "end": 949
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 949,
    "end": 950
  },
  {
    "type": "Identifier",
    "value": "second",
    "start": 950,
    "end": 956
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 956,
    "end": 957
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 958,
    "end": 963
  },
  {
    "type": "Identifier",
    "value": "o",
    "start": 964,
    "end": 965
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 965,
    "end": 966
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 967,
    "end": 968
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 969,
    "end": 970
  },
  {
    "type": "Identifier",
    "value": "ro",
    "start": 971,
    "end": 973
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 973,
    "end": 974
  },
  {
    "type": "Identifier",
    "value": "len",
    "start": 974,
    "end": 977
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 977,
    "end": 978
  }
]
```
