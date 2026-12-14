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
        "name": "Update",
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
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 12,
            "end": 13
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TUpdate",
              "optional": false,
              "typeAnnotation": null,
              "start": 15,
              "end": 22
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 15,
            "end": 22
          }
        ],
        "start": 11,
        "end": 23
      },
      "typeAnnotation": {
        "type": "TSIntersectionType",
        "types": [
          {
            "type": "TSMappedType",
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 29,
              "end": 30
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Exclude",
                "optional": false,
                "typeAnnotation": null,
                "start": 34,
                "end": 41
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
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
                        "start": 48,
                        "end": 49
                      },
                      "typeArguments": null,
                      "start": 48,
                      "end": 49
                    },
                    "start": 42,
                    "end": 49
                  },
                  {
                    "type": "TSTypeOperator",
                    "operator": "keyof",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TUpdate",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 57,
                        "end": 64
                      },
                      "typeArguments": null,
                      "start": 57,
                      "end": 64
                    },
                    "start": 51,
                    "end": 64
                  }
                ],
                "start": 41,
                "end": 65
              },
              "start": 34,
              "end": 65
            },
            "nameType": null,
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
                  "start": 68,
                  "end": 69
                },
                "typeArguments": null,
                "start": 68,
                "end": 69
              },
              "indexType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 70,
                  "end": 71
                },
                "typeArguments": null,
                "start": 70,
                "end": 71
              },
              "start": 68,
              "end": 72
            },
            "optional": false,
            "readonly": null,
            "start": 26,
            "end": 74
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "TUpdate",
              "optional": false,
              "typeAnnotation": null,
              "start": 77,
              "end": 84
            },
            "typeArguments": null,
            "start": 77,
            "end": 84
          }
        ],
        "start": 26,
        "end": 84
      },
      "declare": false,
      "start": 0,
      "end": 85
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Simplify",
        "optional": false,
        "typeAnnotation": null,
        "start": 91,
        "end": 99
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
              "start": 100,
              "end": 101
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 100,
            "end": 101
          }
        ],
        "start": 99,
        "end": 102
      },
      "typeAnnotation": {
        "type": "TSIntersectionType",
        "types": [
          {
            "type": "TSMappedType",
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 108,
              "end": 109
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
                  "start": 119,
                  "end": 120
                },
                "typeArguments": null,
                "start": 119,
                "end": 120
              },
              "start": 113,
              "end": 120
            },
            "nameType": null,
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
                  "start": 123,
                  "end": 124
                },
                "typeArguments": null,
                "start": 123,
                "end": 124
              },
              "indexType": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 125,
                  "end": 126
                },
                "typeArguments": null,
                "start": 125,
                "end": 126
              },
              "start": 123,
              "end": 127
            },
            "optional": false,
            "readonly": null,
            "start": 105,
            "end": 129
          },
          {
            "type": "TSTypeLiteral",
            "members": [],
            "start": 132,
            "end": 134
          }
        ],
        "start": 105,
        "end": 134
      },
      "declare": false,
      "start": 86,
      "end": 135
    },
    {
      "type": "TSInterfaceDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ColumnBaseConfig",
        "optional": false,
        "typeAnnotation": null,
        "start": 146,
        "end": 162
      },
      "typeParameters": null,
      "extends": [],
      "body": {
        "type": "TSInterfaceBody",
        "body": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "data",
              "optional": false,
              "typeAnnotation": null,
              "start": 169,
              "end": 173
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSUnknownKeyword",
                "start": 175,
                "end": 182
              },
              "start": 173,
              "end": 182
            },
            "accessibility": null,
            "static": false,
            "start": 169,
            "end": 183
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "notNull",
              "optional": false,
              "typeAnnotation": null,
              "start": 188,
              "end": 195
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSBooleanKeyword",
                "start": 197,
                "end": 204
              },
              "start": 195,
              "end": 204
            },
            "accessibility": null,
            "static": false,
            "start": 188,
            "end": 205
          }
        ],
        "start": 163,
        "end": 207
      },
      "declare": false,
      "start": 136,
      "end": 207
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ColumnTypeConfig",
        "optional": false,
        "typeAnnotation": null,
        "start": 213,
        "end": 229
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
              "start": 230,
              "end": 231
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "ColumnBaseConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 240,
                "end": 256
              },
              "typeArguments": null,
              "start": 240,
              "end": 256
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 230,
            "end": 256
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TTypeConfig",
              "optional": false,
              "typeAnnotation": null,
              "start": 258,
              "end": 269
            },
            "constraint": {
              "type": "TSObjectKeyword",
              "start": 278,
              "end": 284
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 258,
            "end": 284
          }
        ],
        "start": 229,
        "end": 285
      },
      "typeAnnotation": {
        "type": "TSIntersectionType",
        "types": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 288,
              "end": 289
            },
            "typeArguments": null,
            "start": 288,
            "end": 289
          },
          {
            "type": "TSTypeLiteral",
            "members": [],
            "start": 292,
            "end": 294
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "TTypeConfig",
              "optional": false,
              "typeAnnotation": null,
              "start": 297,
              "end": 308
            },
            "typeArguments": null,
            "start": 297,
            "end": 308
          }
        ],
        "start": 288,
        "end": 308
      },
      "declare": false,
      "start": 208,
      "end": 309
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Column",
        "optional": false,
        "typeAnnotation": null,
        "start": 333,
        "end": 339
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
              "start": 340,
              "end": 341
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "ColumnBaseConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 350,
                "end": 366
              },
              "typeArguments": null,
              "start": 350,
              "end": 366
            },
            "default": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "ColumnBaseConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 369,
                "end": 385
              },
              "typeArguments": null,
              "start": 369,
              "end": 385
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 340,
            "end": 385
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TTypeConfig",
              "optional": false,
              "typeAnnotation": null,
              "start": 387,
              "end": 398
            },
            "constraint": {
              "type": "TSObjectKeyword",
              "start": 407,
              "end": 413
            },
            "default": {
              "type": "TSObjectKeyword",
              "start": 416,
              "end": 422
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 387,
            "end": 422
          }
        ],
        "start": 339,
        "end": 423
      },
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
              "name": "table",
              "optional": false,
              "typeAnnotation": null,
              "start": 439,
              "end": 444
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Table",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 446,
                  "end": 451
                },
                "typeArguments": null,
                "start": 446,
                "end": 451
              },
              "start": 444,
              "end": 451
            },
            "value": null,
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": true,
            "accessibility": null,
            "start": 430,
            "end": 452
          },
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "_",
              "optional": false,
              "typeAnnotation": null,
              "start": 466,
              "end": 467
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "ColumnTypeConfig",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 469,
                  "end": 485
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 486,
                        "end": 487
                      },
                      "typeArguments": null,
                      "start": 486,
                      "end": 487
                    },
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TTypeConfig",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 489,
                        "end": 500
                      },
                      "typeArguments": null,
                      "start": 489,
                      "end": 500
                    }
                  ],
                  "start": 485,
                  "end": 501
                },
                "start": 469,
                "end": 501
              },
              "start": 467,
              "end": 501
            },
            "value": null,
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": true,
            "accessibility": null,
            "start": 457,
            "end": 502
          }
        ],
        "start": 424,
        "end": 504
      },
      "abstract": true,
      "declare": true,
      "start": 310,
      "end": 504
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "AnyColumn",
        "optional": false,
        "typeAnnotation": null,
        "start": 510,
        "end": 519
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TPartial",
              "optional": false,
              "typeAnnotation": null,
              "start": 520,
              "end": 528
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Partial",
                "optional": false,
                "typeAnnotation": null,
                "start": 537,
                "end": 544
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "ColumnBaseConfig",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 545,
                      "end": 561
                    },
                    "typeArguments": null,
                    "start": 545,
                    "end": 561
                  }
                ],
                "start": 544,
                "end": 562
              },
              "start": 537,
              "end": 562
            },
            "default": {
              "type": "TSTypeLiteral",
              "members": [],
              "start": 565,
              "end": 567
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 520,
            "end": 567
          }
        ],
        "start": 519,
        "end": 568
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Column",
          "optional": false,
          "typeAnnotation": null,
          "start": 571,
          "end": 577
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Required",
                "optional": false,
                "typeAnnotation": null,
                "start": 578,
                "end": 586
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "Update",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 587,
                      "end": 593
                    },
                    "typeArguments": {
                      "type": "TSTypeParameterInstantiation",
                      "params": [
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "ColumnBaseConfig",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 594,
                            "end": 610
                          },
                          "typeArguments": null,
                          "start": 594,
                          "end": 610
                        },
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "TPartial",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 612,
                            "end": 620
                          },
                          "typeArguments": null,
                          "start": 612,
                          "end": 620
                        }
                      ],
                      "start": 593,
                      "end": 621
                    },
                    "start": 587,
                    "end": 621
                  }
                ],
                "start": 586,
                "end": 622
              },
              "start": 578,
              "end": 622
            }
          ],
          "start": 577,
          "end": 623
        },
        "start": 571,
        "end": 623
      },
      "declare": false,
      "start": 505,
      "end": 624
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "GetColumnData",
        "optional": false,
        "typeAnnotation": null,
        "start": 630,
        "end": 643
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TColumn",
              "optional": false,
              "typeAnnotation": null,
              "start": 644,
              "end": 651
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Column",
                "optional": false,
                "typeAnnotation": null,
                "start": 660,
                "end": 666
              },
              "typeArguments": null,
              "start": 660,
              "end": 666
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 644,
            "end": 666
          }
        ],
        "start": 643,
        "end": 667
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSIndexedAccessType",
          "objectType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "TColumn",
                "optional": false,
                "typeAnnotation": null,
                "start": 670,
                "end": 677
              },
              "typeArguments": null,
              "start": 670,
              "end": 677
            },
            "indexType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "_",
                "raw": "'_'",
                "start": 678,
                "end": 681
              },
              "start": 678,
              "end": 681
            },
            "start": 670,
            "end": 682
          },
          "indexType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "notNull",
              "raw": "'notNull'",
              "start": 683,
              "end": 692
            },
            "start": 683,
            "end": 692
          },
          "start": 670,
          "end": 693
        },
        "extendsType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": true,
            "raw": "true",
            "start": 702,
            "end": 706
          },
          "start": 702,
          "end": 706
        },
        "trueType": {
          "type": "TSIndexedAccessType",
          "objectType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "TColumn",
                "optional": false,
                "typeAnnotation": null,
                "start": 709,
                "end": 716
              },
              "typeArguments": null,
              "start": 709,
              "end": 716
            },
            "indexType": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": "_",
                "raw": "'_'",
                "start": 717,
                "end": 720
              },
              "start": 717,
              "end": 720
            },
            "start": 709,
            "end": 721
          },
          "indexType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "data",
              "raw": "'data'",
              "start": 722,
              "end": 728
            },
            "start": 722,
            "end": 728
          },
          "start": 709,
          "end": 729
        },
        "falseType": {
          "type": "TSUnionType",
          "types": [
            {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSIndexedAccessType",
                "objectType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "TColumn",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 732,
                    "end": 739
                  },
                  "typeArguments": null,
                  "start": 732,
                  "end": 739
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "_",
                    "raw": "'_'",
                    "start": 740,
                    "end": 743
                  },
                  "start": 740,
                  "end": 743
                },
                "start": 732,
                "end": 744
              },
              "indexType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "data",
                  "raw": "'data'",
                  "start": 745,
                  "end": 751
                },
                "start": 745,
                "end": 751
              },
              "start": 732,
              "end": 752
            },
            {
              "type": "TSNullKeyword",
              "start": 755,
              "end": 759
            }
          ],
          "start": 732,
          "end": 759
        },
        "start": 670,
        "end": 759
      },
      "declare": false,
      "start": 625,
      "end": 760
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "RequiredKeyOnly",
        "optional": false,
        "typeAnnotation": null,
        "start": 766,
        "end": 781
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TKey",
              "optional": false,
              "typeAnnotation": null,
              "start": 782,
              "end": 786
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 795,
              "end": 801
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 782,
            "end": 801
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 803,
              "end": 804
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Column",
                "optional": false,
                "typeAnnotation": null,
                "start": 813,
                "end": 819
              },
              "typeArguments": null,
              "start": 813,
              "end": 819
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 803,
            "end": 819
          }
        ],
        "start": 781,
        "end": 820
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
            "start": 823,
            "end": 824
          },
          "typeArguments": null,
          "start": 823,
          "end": 824
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "AnyColumn",
            "optional": false,
            "typeAnnotation": null,
            "start": 833,
            "end": 842
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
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
                      "name": "notNull",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 845,
                      "end": 852
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": true,
                          "raw": "true",
                          "start": 854,
                          "end": 858
                        },
                        "start": 854,
                        "end": 858
                      },
                      "start": 852,
                      "end": 858
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 845,
                    "end": 859
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "hasDefault",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 860,
                      "end": 870
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": false,
                          "raw": "false",
                          "start": 872,
                          "end": 877
                        },
                        "start": 872,
                        "end": 877
                      },
                      "start": 870,
                      "end": 877
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 860,
                    "end": 877
                  }
                ],
                "start": 843,
                "end": 879
              }
            ],
            "start": 842,
            "end": 880
          },
          "start": 833,
          "end": 880
        },
        "trueType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "TKey",
            "optional": false,
            "typeAnnotation": null,
            "start": 883,
            "end": 887
          },
          "typeArguments": null,
          "start": 883,
          "end": 887
        },
        "falseType": {
          "type": "TSNeverKeyword",
          "start": 890,
          "end": 895
        },
        "start": 823,
        "end": 895
      },
      "declare": false,
      "start": 761,
      "end": 896
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "OptionalKeyOnly",
        "optional": false,
        "typeAnnotation": null,
        "start": 902,
        "end": 917
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TKey",
              "optional": false,
              "typeAnnotation": null,
              "start": 918,
              "end": 922
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 931,
              "end": 937
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 918,
            "end": 937
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 939,
              "end": 940
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Column",
                "optional": false,
                "typeAnnotation": null,
                "start": 949,
                "end": 955
              },
              "typeArguments": null,
              "start": 949,
              "end": 955
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 939,
            "end": 955
          }
        ],
        "start": 917,
        "end": 956
      },
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "TKey",
            "optional": false,
            "typeAnnotation": null,
            "start": 959,
            "end": 963
          },
          "typeArguments": null,
          "start": 959,
          "end": 963
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "RequiredKeyOnly",
            "optional": false,
            "typeAnnotation": null,
            "start": 972,
            "end": 987
          },
          "typeArguments": {
            "type": "TSTypeParameterInstantiation",
            "params": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "TKey",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 988,
                  "end": 992
                },
                "typeArguments": null,
                "start": 988,
                "end": 992
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "T",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 994,
                  "end": 995
                },
                "typeArguments": null,
                "start": 994,
                "end": 995
              }
            ],
            "start": 987,
            "end": 996
          },
          "start": 972,
          "end": 996
        },
        "trueType": {
          "type": "TSNeverKeyword",
          "start": 999,
          "end": 1004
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
              "start": 1011,
              "end": 1012
            },
            "typeArguments": null,
            "start": 1011,
            "end": 1012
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
                  "name": "_",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1023,
                  "end": 1024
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
                          "name": "generated",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1028,
                          "end": 1037
                        },
                        "typeAnnotation": {
                          "type": "TSTypeAnnotation",
                          "typeAnnotation": {
                            "type": "TSUndefinedKeyword",
                            "start": 1039,
                            "end": 1048
                          },
                          "start": 1037,
                          "end": 1048
                        },
                        "accessibility": null,
                        "static": false,
                        "start": 1028,
                        "end": 1048
                      }
                    ],
                    "start": 1026,
                    "end": 1050
                  },
                  "start": 1024,
                  "end": 1050
                },
                "accessibility": null,
                "static": false,
                "start": 1023,
                "end": 1050
              }
            ],
            "start": 1021,
            "end": 1052
          },
          "trueType": {
            "type": "TSConditionalType",
            "checkType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 1056,
                "end": 1057
              },
              "typeArguments": null,
              "start": 1056,
              "end": 1057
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
                    "name": "_",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1068,
                    "end": 1069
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
                            "name": "identity",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1073,
                            "end": 1081
                          },
                          "typeAnnotation": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSUndefinedKeyword",
                              "start": 1083,
                              "end": 1092
                            },
                            "start": 1081,
                            "end": 1092
                          },
                          "accessibility": null,
                          "static": false,
                          "start": 1073,
                          "end": 1092
                        }
                      ],
                      "start": 1071,
                      "end": 1094
                    },
                    "start": 1069,
                    "end": 1094
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1068,
                  "end": 1094
                }
              ],
              "start": 1066,
              "end": 1096
            },
            "trueType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "TKey",
                "optional": false,
                "typeAnnotation": null,
                "start": 1099,
                "end": 1103
              },
              "typeArguments": null,
              "start": 1099,
              "end": 1103
            },
            "falseType": {
              "type": "TSNeverKeyword",
              "start": 1106,
              "end": 1111
            },
            "start": 1056,
            "end": 1111
          },
          "falseType": {
            "type": "TSNeverKeyword",
            "start": 1115,
            "end": 1120
          },
          "start": 1011,
          "end": 1120
        },
        "start": 959,
        "end": 1120
      },
      "declare": false,
      "start": 897,
      "end": 1121
    },
    {
      "type": "TSInterfaceDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "TableConfig",
        "optional": false,
        "typeAnnotation": null,
        "start": 1132,
        "end": 1143
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TColumn",
              "optional": false,
              "typeAnnotation": null,
              "start": 1144,
              "end": 1151
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Column",
                "optional": false,
                "typeAnnotation": null,
                "start": 1160,
                "end": 1166
              },
              "typeArguments": null,
              "start": 1160,
              "end": 1166
            },
            "default": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Column",
                "optional": false,
                "typeAnnotation": null,
                "start": 1169,
                "end": 1175
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSAnyKeyword",
                    "start": 1176,
                    "end": 1179
                  }
                ],
                "start": 1175,
                "end": 1180
              },
              "start": 1169,
              "end": 1180
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 1144,
            "end": 1180
          }
        ],
        "start": 1143,
        "end": 1181
      },
      "extends": [],
      "body": {
        "type": "TSInterfaceBody",
        "body": [
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": false,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "columns",
              "optional": false,
              "typeAnnotation": null,
              "start": 1188,
              "end": 1195
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Record",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1197,
                  "end": 1203
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSStringKeyword",
                      "start": 1204,
                      "end": 1210
                    },
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TColumn",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1212,
                        "end": 1219
                      },
                      "typeArguments": null,
                      "start": 1212,
                      "end": 1219
                    }
                  ],
                  "start": 1203,
                  "end": 1220
                },
                "start": 1197,
                "end": 1220
              },
              "start": 1195,
              "end": 1220
            },
            "accessibility": null,
            "static": false,
            "start": 1188,
            "end": 1221
          }
        ],
        "start": 1182,
        "end": 1223
      },
      "declare": false,
      "start": 1122,
      "end": 1223
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Table",
        "optional": false,
        "typeAnnotation": null,
        "start": 1238,
        "end": 1243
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
              "start": 1244,
              "end": 1245
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "TableConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 1254,
                "end": 1265
              },
              "typeArguments": null,
              "start": 1254,
              "end": 1265
            },
            "default": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "TableConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 1268,
                "end": 1279
              },
              "typeArguments": null,
              "start": 1268,
              "end": 1279
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 1244,
            "end": 1279
          }
        ],
        "start": 1243,
        "end": 1280
      },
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
              "name": "_",
              "optional": false,
              "typeAnnotation": null,
              "start": 1296,
              "end": 1297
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
                    "readonly": true,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "columns",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1318,
                      "end": 1325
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
                            "start": 1327,
                            "end": 1328
                          },
                          "typeArguments": null,
                          "start": 1327,
                          "end": 1328
                        },
                        "indexType": {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "columns",
                            "raw": "'columns'",
                            "start": 1329,
                            "end": 1338
                          },
                          "start": 1329,
                          "end": 1338
                        },
                        "start": 1327,
                        "end": 1339
                      },
                      "start": 1325,
                      "end": 1339
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1309,
                    "end": 1340
                  }
                ],
                "start": 1299,
                "end": 1346
              },
              "start": 1297,
              "end": 1346
            },
            "value": null,
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": true,
            "accessibility": null,
            "start": 1287,
            "end": 1347
          },
          {
            "type": "PropertyDefinition",
            "decorators": [],
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "$inferInsert",
              "optional": false,
              "typeAnnotation": null,
              "start": 1361,
              "end": 1373
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "InferInsertModel",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1375,
                  "end": 1391
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Table",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1392,
                        "end": 1397
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1398,
                              "end": 1399
                            },
                            "typeArguments": null,
                            "start": 1398,
                            "end": 1399
                          }
                        ],
                        "start": 1397,
                        "end": 1400
                      },
                      "start": 1392,
                      "end": 1400
                    }
                  ],
                  "start": 1391,
                  "end": 1401
                },
                "start": 1375,
                "end": 1401
              },
              "start": 1373,
              "end": 1401
            },
            "value": null,
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": true,
            "accessibility": null,
            "start": 1352,
            "end": 1402
          }
        ],
        "start": 1281,
        "end": 1404
      },
      "abstract": false,
      "declare": true,
      "start": 1224,
      "end": 1404
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "InferModelFromColumns",
        "optional": false,
        "typeAnnotation": null,
        "start": 1410,
        "end": 1431
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TColumns",
              "optional": false,
              "typeAnnotation": null,
              "start": 1432,
              "end": 1440
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Record",
                "optional": false,
                "typeAnnotation": null,
                "start": 1449,
                "end": 1455
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSStringKeyword",
                    "start": 1456,
                    "end": 1462
                  },
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "Column",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1464,
                      "end": 1470
                    },
                    "typeArguments": null,
                    "start": 1464,
                    "end": 1470
                  }
                ],
                "start": 1455,
                "end": 1471
              },
              "start": 1449,
              "end": 1471
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1432,
            "end": 1471
          }
        ],
        "start": 1431,
        "end": 1472
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "Simplify",
          "optional": false,
          "typeAnnotation": null,
          "start": 1475,
          "end": 1483
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSIntersectionType",
              "types": [
                {
                  "type": "TSMappedType",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Key",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1491,
                    "end": 1494
                  },
                  "constraint": {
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
                            "name": "TColumns",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1504,
                            "end": 1512
                          },
                          "typeArguments": null,
                          "start": 1504,
                          "end": 1512
                        },
                        "start": 1498,
                        "end": 1512
                      },
                      {
                        "type": "TSStringKeyword",
                        "start": 1515,
                        "end": 1521
                      }
                    ],
                    "start": 1498,
                    "end": 1521
                  },
                  "nameType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "RequiredKeyOnly",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1525,
                      "end": 1540
                    },
                    "typeArguments": {
                      "type": "TSTypeParameterInstantiation",
                      "params": [
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Key",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1541,
                            "end": 1544
                          },
                          "typeArguments": null,
                          "start": 1541,
                          "end": 1544
                        },
                        {
                          "type": "TSIndexedAccessType",
                          "objectType": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "TColumns",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1546,
                              "end": 1554
                            },
                            "typeArguments": null,
                            "start": 1546,
                            "end": 1554
                          },
                          "indexType": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Key",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1555,
                              "end": 1558
                            },
                            "typeArguments": null,
                            "start": 1555,
                            "end": 1558
                          },
                          "start": 1546,
                          "end": 1559
                        }
                      ],
                      "start": 1540,
                      "end": 1560
                    },
                    "start": 1525,
                    "end": 1560
                  },
                  "typeAnnotation": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "GetColumnData",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1563,
                      "end": 1576
                    },
                    "typeArguments": {
                      "type": "TSTypeParameterInstantiation",
                      "params": [
                        {
                          "type": "TSIndexedAccessType",
                          "objectType": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "TColumns",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1577,
                              "end": 1585
                            },
                            "typeArguments": null,
                            "start": 1577,
                            "end": 1585
                          },
                          "indexType": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Key",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1586,
                              "end": 1589
                            },
                            "typeArguments": null,
                            "start": 1586,
                            "end": 1589
                          },
                          "start": 1577,
                          "end": 1590
                        }
                      ],
                      "start": 1576,
                      "end": 1591
                    },
                    "start": 1563,
                    "end": 1591
                  },
                  "optional": false,
                  "readonly": null,
                  "start": 1484,
                  "end": 1594
                },
                {
                  "type": "TSMappedType",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Key",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1604,
                    "end": 1607
                  },
                  "constraint": {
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
                            "name": "TColumns",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1617,
                            "end": 1625
                          },
                          "typeArguments": null,
                          "start": 1617,
                          "end": 1625
                        },
                        "start": 1611,
                        "end": 1625
                      },
                      {
                        "type": "TSStringKeyword",
                        "start": 1628,
                        "end": 1634
                      }
                    ],
                    "start": 1611,
                    "end": 1634
                  },
                  "nameType": {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "OptionalKeyOnly",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1638,
                      "end": 1653
                    },
                    "typeArguments": {
                      "type": "TSTypeParameterInstantiation",
                      "params": [
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Key",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1654,
                            "end": 1657
                          },
                          "typeArguments": null,
                          "start": 1654,
                          "end": 1657
                        },
                        {
                          "type": "TSIndexedAccessType",
                          "objectType": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "TColumns",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1659,
                              "end": 1667
                            },
                            "typeArguments": null,
                            "start": 1659,
                            "end": 1667
                          },
                          "indexType": {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Key",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1668,
                              "end": 1671
                            },
                            "typeArguments": null,
                            "start": 1668,
                            "end": 1671
                          },
                          "start": 1659,
                          "end": 1672
                        }
                      ],
                      "start": 1653,
                      "end": 1673
                    },
                    "start": 1638,
                    "end": 1673
                  },
                  "typeAnnotation": {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "GetColumnData",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1677,
                          "end": 1690
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSIndexedAccessType",
                              "objectType": {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "TColumns",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 1691,
                                  "end": 1699
                                },
                                "typeArguments": null,
                                "start": 1691,
                                "end": 1699
                              },
                              "indexType": {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "Key",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 1700,
                                  "end": 1703
                                },
                                "typeArguments": null,
                                "start": 1700,
                                "end": 1703
                              },
                              "start": 1691,
                              "end": 1704
                            }
                          ],
                          "start": 1690,
                          "end": 1705
                        },
                        "start": 1677,
                        "end": 1705
                      },
                      {
                        "type": "TSUndefinedKeyword",
                        "start": 1708,
                        "end": 1717
                      }
                    ],
                    "start": 1677,
                    "end": 1717
                  },
                  "optional": true,
                  "readonly": null,
                  "start": 1597,
                  "end": 1720
                }
              ],
              "start": 1484,
              "end": 1720
            }
          ],
          "start": 1483,
          "end": 1721
        },
        "start": 1475,
        "end": 1721
      },
      "declare": false,
      "start": 1405,
      "end": 1722
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "InferInsertModel",
        "optional": false,
        "typeAnnotation": null,
        "start": 1728,
        "end": 1744
      },
      "typeParameters": {
        "type": "TSTypeParameterDeclaration",
        "params": [
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TTable",
              "optional": false,
              "typeAnnotation": null,
              "start": 1745,
              "end": 1751
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "Table",
                "optional": false,
                "typeAnnotation": null,
                "start": 1760,
                "end": 1765
              },
              "typeArguments": null,
              "start": 1760,
              "end": 1765
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 1745,
            "end": 1765
          }
        ],
        "start": 1744,
        "end": 1766
      },
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "InferModelFromColumns",
          "optional": false,
          "typeAnnotation": null,
          "start": 1769,
          "end": 1790
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSIndexedAccessType",
              "objectType": {
                "type": "TSIndexedAccessType",
                "objectType": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "TTable",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1791,
                    "end": 1797
                  },
                  "typeArguments": null,
                  "start": 1791,
                  "end": 1797
                },
                "indexType": {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "_",
                    "raw": "'_'",
                    "start": 1798,
                    "end": 1801
                  },
                  "start": 1798,
                  "end": 1801
                },
                "start": 1791,
                "end": 1802
              },
              "indexType": {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "columns",
                  "raw": "'columns'",
                  "start": 1803,
                  "end": 1812
                },
                "start": 1803,
                "end": 1812
              },
              "start": 1791,
              "end": 1813
            }
          ],
          "start": 1790,
          "end": 1814
        },
        "start": 1769,
        "end": 1814
      },
      "declare": false,
      "start": 1723,
      "end": 1815
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SQLiteTableConfig",
        "optional": false,
        "typeAnnotation": null,
        "start": 1821,
        "end": 1838
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeReference",
        "typeName": {
          "type": "Identifier",
          "decorators": [],
          "name": "TableConfig",
          "optional": false,
          "typeAnnotation": null,
          "start": 1841,
          "end": 1852
        },
        "typeArguments": {
          "type": "TSTypeParameterInstantiation",
          "params": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "SQLiteColumn",
                "optional": false,
                "typeAnnotation": null,
                "start": 1853,
                "end": 1865
              },
              "typeArguments": {
                "type": "TSTypeParameterInstantiation",
                "params": [
                  {
                    "type": "TSAnyKeyword",
                    "start": 1866,
                    "end": 1869
                  }
                ],
                "start": 1865,
                "end": 1870
              },
              "start": 1853,
              "end": 1870
            }
          ],
          "start": 1852,
          "end": 1871
        },
        "start": 1841,
        "end": 1871
      },
      "declare": false,
      "start": 1816,
      "end": 1872
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SQLiteTable",
        "optional": false,
        "typeAnnotation": null,
        "start": 1887,
        "end": 1898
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
              "start": 1899,
              "end": 1900
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "SQLiteTableConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 1909,
                "end": 1926
              },
              "typeArguments": null,
              "start": 1909,
              "end": 1926
            },
            "default": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "SQLiteTableConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 1929,
                "end": 1946
              },
              "typeArguments": null,
              "start": 1929,
              "end": 1946
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 1899,
            "end": 1946
          }
        ],
        "start": 1898,
        "end": 1947
      },
      "superClass": {
        "type": "Identifier",
        "decorators": [],
        "name": "Table",
        "optional": false,
        "typeAnnotation": null,
        "start": 1956,
        "end": 1961
      },
      "superTypeArguments": {
        "type": "TSTypeParameterInstantiation",
        "params": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 1962,
              "end": 1963
            },
            "typeArguments": null,
            "start": 1962,
            "end": 1963
          }
        ],
        "start": 1961,
        "end": 1964
      },
      "implements": [],
      "body": {
        "type": "ClassBody",
        "body": [],
        "start": 1965,
        "end": 1967
      },
      "abstract": false,
      "declare": true,
      "start": 1873,
      "end": 1967
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SQLiteColumn",
        "optional": false,
        "typeAnnotation": null,
        "start": 1991,
        "end": 2003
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
              "start": 2004,
              "end": 2005
            },
            "constraint": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "ColumnBaseConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 2014,
                "end": 2030
              },
              "typeArguments": null,
              "start": 2014,
              "end": 2030
            },
            "default": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "ColumnBaseConfig",
                "optional": false,
                "typeAnnotation": null,
                "start": 2033,
                "end": 2049
              },
              "typeArguments": null,
              "start": 2033,
              "end": 2049
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 2004,
            "end": 2049
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "TTypeConfig",
              "optional": false,
              "typeAnnotation": null,
              "start": 2051,
              "end": 2062
            },
            "constraint": {
              "type": "TSObjectKeyword",
              "start": 2071,
              "end": 2077
            },
            "default": {
              "type": "TSTypeLiteral",
              "members": [],
              "start": 2080,
              "end": 2082
            },
            "in": false,
            "out": false,
            "const": false,
            "start": 2051,
            "end": 2082
          }
        ],
        "start": 2003,
        "end": 2083
      },
      "superClass": {
        "type": "Identifier",
        "decorators": [],
        "name": "Column",
        "optional": false,
        "typeAnnotation": null,
        "start": 2096,
        "end": 2102
      },
      "superTypeArguments": {
        "type": "TSTypeParameterInstantiation",
        "params": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "T",
              "optional": false,
              "typeAnnotation": null,
              "start": 2103,
              "end": 2104
            },
            "typeArguments": null,
            "start": 2103,
            "end": 2104
          },
          {
            "type": "TSIntersectionType",
            "types": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "TTypeConfig",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2106,
                  "end": 2117
                },
                "typeArguments": null,
                "start": 2106,
                "end": 2117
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
                      "name": "dialect",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2122,
                      "end": 2129
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "sqlite",
                          "raw": "'sqlite'",
                          "start": 2131,
                          "end": 2139
                        },
                        "start": 2131,
                        "end": 2139
                      },
                      "start": 2129,
                      "end": 2139
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 2122,
                    "end": 2139
                  }
                ],
                "start": 2120,
                "end": 2141
              }
            ],
            "start": 2106,
            "end": 2141
          }
        ],
        "start": 2102,
        "end": 2142
      },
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
              "name": "table",
              "optional": false,
              "typeAnnotation": null,
              "start": 2158,
              "end": 2163
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SQLiteTable",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2165,
                  "end": 2176
                },
                "typeArguments": null,
                "start": 2165,
                "end": 2176
              },
              "start": 2163,
              "end": 2176
            },
            "value": null,
            "computed": false,
            "static": false,
            "declare": false,
            "override": false,
            "optional": false,
            "definite": false,
            "readonly": true,
            "accessibility": null,
            "start": 2149,
            "end": 2177
          }
        ],
        "start": 2143,
        "end": 2179
      },
      "abstract": true,
      "declare": true,
      "start": 1968,
      "end": 2179
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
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
                  "type": "TSTupleType",
                  "elementTypes": [
                    {
                      "type": "TSIndexedAccessType",
                      "objectType": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "SQLiteTable",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2197,
                          "end": 2208
                        },
                        "typeArguments": null,
                        "start": 2197,
                        "end": 2208
                      },
                      "indexType": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "$inferInsert",
                          "raw": "\"$inferInsert\"",
                          "start": 2209,
                          "end": 2223
                        },
                        "start": 2209,
                        "end": 2223
                      },
                      "start": 2197,
                      "end": 2224
                    }
                  ],
                  "start": 2196,
                  "end": 2225
                },
                "start": 2194,
                "end": 2225
              },
              "start": 2193,
              "end": 2225
            },
            "init": {
              "type": "Literal",
              "value": 0,
              "raw": "0",
              "start": 2228,
              "end": 2229
            },
            "definite": false,
            "start": 2193,
            "end": 2229
          }
        ],
        "declare": false,
        "start": 2187,
        "end": 2230
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 2180,
      "end": 2230
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 2230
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
    "value": "Update",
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
    "type": "Punctuator",
    "value": ",",
    "start": 13,
    "end": 14
  },
  {
    "type": "Identifier",
    "value": "TUpdate",
    "start": 15,
    "end": 22
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 22,
    "end": 23
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 24,
    "end": 25
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 26,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 28,
    "end": 29
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 29,
    "end": 30
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 31,
    "end": 33
  },
  {
    "type": "Identifier",
    "value": "Exclude",
    "start": 34,
    "end": 41
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 41,
    "end": 42
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 42,
    "end": 47
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 48,
    "end": 49
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 49,
    "end": 50
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 51,
    "end": 56
  },
  {
    "type": "Identifier",
    "value": "TUpdate",
    "start": 57,
    "end": 64
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 64,
    "end": 65
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 65,
    "end": 66
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 66,
    "end": 67
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 68,
    "end": 69
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 69,
    "end": 70
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 70,
    "end": 71
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 71,
    "end": 72
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 73,
    "end": 74
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 75,
    "end": 76
  },
  {
    "type": "Identifier",
    "value": "TUpdate",
    "start": 77,
    "end": 84
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 84,
    "end": 85
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 86,
    "end": 90
  },
  {
    "type": "Identifier",
    "value": "Simplify",
    "start": 91,
    "end": 99
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 99,
    "end": 100
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 100,
    "end": 101
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 101,
    "end": 102
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 103,
    "end": 104
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 105,
    "end": 106
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 107,
    "end": 108
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 108,
    "end": 109
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 110,
    "end": 112
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 113,
    "end": 118
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 119,
    "end": 120
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 120,
    "end": 121
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 121,
    "end": 122
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 123,
    "end": 124
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 124,
    "end": 125
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 125,
    "end": 126
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 126,
    "end": 127
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 128,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 130,
    "end": 131
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 132,
    "end": 133
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 133,
    "end": 134
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 134,
    "end": 135
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 136,
    "end": 145
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 146,
    "end": 162
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 163,
    "end": 164
  },
  {
    "type": "Identifier",
    "value": "data",
    "start": 169,
    "end": 173
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 173,
    "end": 174
  },
  {
    "type": "Identifier",
    "value": "unknown",
    "start": 175,
    "end": 182
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 182,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "notNull",
    "start": 188,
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
    "value": "boolean",
    "start": 197,
    "end": 204
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 204,
    "end": 205
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 206,
    "end": 207
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 208,
    "end": 212
  },
  {
    "type": "Identifier",
    "value": "ColumnTypeConfig",
    "start": 213,
    "end": 229
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 229,
    "end": 230
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 230,
    "end": 231
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 232,
    "end": 239
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 240,
    "end": 256
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 256,
    "end": 257
  },
  {
    "type": "Identifier",
    "value": "TTypeConfig",
    "start": 258,
    "end": 269
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 270,
    "end": 277
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 278,
    "end": 284
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 284,
    "end": 285
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 286,
    "end": 287
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 288,
    "end": 289
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 290,
    "end": 291
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 292,
    "end": 293
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 293,
    "end": 294
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 295,
    "end": 296
  },
  {
    "type": "Identifier",
    "value": "TTypeConfig",
    "start": 297,
    "end": 308
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 308,
    "end": 309
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 310,
    "end": 317
  },
  {
    "type": "Identifier",
    "value": "abstract",
    "start": 318,
    "end": 326
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 327,
    "end": 332
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 333,
    "end": 339
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 339,
    "end": 340
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 340,
    "end": 341
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 342,
    "end": 349
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 350,
    "end": 366
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 367,
    "end": 368
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 369,
    "end": 385
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 385,
    "end": 386
  },
  {
    "type": "Identifier",
    "value": "TTypeConfig",
    "start": 387,
    "end": 398
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 399,
    "end": 406
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 407,
    "end": 413
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 414,
    "end": 415
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 416,
    "end": 422
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 422,
    "end": 423
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 424,
    "end": 425
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 430,
    "end": 438
  },
  {
    "type": "Identifier",
    "value": "table",
    "start": 439,
    "end": 444
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 444,
    "end": 445
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 446,
    "end": 451
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 451,
    "end": 452
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 457,
    "end": 465
  },
  {
    "type": "Identifier",
    "value": "_",
    "start": 466,
    "end": 467
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 467,
    "end": 468
  },
  {
    "type": "Identifier",
    "value": "ColumnTypeConfig",
    "start": 469,
    "end": 485
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 485,
    "end": 486
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 486,
    "end": 487
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 487,
    "end": 488
  },
  {
    "type": "Identifier",
    "value": "TTypeConfig",
    "start": 489,
    "end": 500
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 500,
    "end": 501
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 501,
    "end": 502
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 503,
    "end": 504
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 505,
    "end": 509
  },
  {
    "type": "Identifier",
    "value": "AnyColumn",
    "start": 510,
    "end": 519
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 519,
    "end": 520
  },
  {
    "type": "Identifier",
    "value": "TPartial",
    "start": 520,
    "end": 528
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 529,
    "end": 536
  },
  {
    "type": "Identifier",
    "value": "Partial",
    "start": 537,
    "end": 544
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 544,
    "end": 545
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 545,
    "end": 561
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 561,
    "end": 562
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 563,
    "end": 564
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 565,
    "end": 566
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 566,
    "end": 567
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 567,
    "end": 568
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 569,
    "end": 570
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 571,
    "end": 577
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 577,
    "end": 578
  },
  {
    "type": "Identifier",
    "value": "Required",
    "start": 578,
    "end": 586
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 586,
    "end": 587
  },
  {
    "type": "Identifier",
    "value": "Update",
    "start": 587,
    "end": 593
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 593,
    "end": 594
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 594,
    "end": 610
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 610,
    "end": 611
  },
  {
    "type": "Identifier",
    "value": "TPartial",
    "start": 612,
    "end": 620
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 620,
    "end": 621
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 621,
    "end": 622
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 622,
    "end": 623
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 623,
    "end": 624
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 625,
    "end": 629
  },
  {
    "type": "Identifier",
    "value": "GetColumnData",
    "start": 630,
    "end": 643
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 643,
    "end": 644
  },
  {
    "type": "Identifier",
    "value": "TColumn",
    "start": 644,
    "end": 651
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 652,
    "end": 659
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 660,
    "end": 666
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 666,
    "end": 667
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 668,
    "end": 669
  },
  {
    "type": "Identifier",
    "value": "TColumn",
    "start": 670,
    "end": 677
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 677,
    "end": 678
  },
  {
    "type": "String",
    "value": "'_'",
    "start": 678,
    "end": 681
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 681,
    "end": 682
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 682,
    "end": 683
  },
  {
    "type": "String",
    "value": "'notNull'",
    "start": 683,
    "end": 692
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 692,
    "end": 693
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 694,
    "end": 701
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 702,
    "end": 706
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 707,
    "end": 708
  },
  {
    "type": "Identifier",
    "value": "TColumn",
    "start": 709,
    "end": 716
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 716,
    "end": 717
  },
  {
    "type": "String",
    "value": "'_'",
    "start": 717,
    "end": 720
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 720,
    "end": 721
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 721,
    "end": 722
  },
  {
    "type": "String",
    "value": "'data'",
    "start": 722,
    "end": 728
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 728,
    "end": 729
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 730,
    "end": 731
  },
  {
    "type": "Identifier",
    "value": "TColumn",
    "start": 732,
    "end": 739
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 739,
    "end": 740
  },
  {
    "type": "String",
    "value": "'_'",
    "start": 740,
    "end": 743
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 743,
    "end": 744
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 744,
    "end": 745
  },
  {
    "type": "String",
    "value": "'data'",
    "start": 745,
    "end": 751
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 751,
    "end": 752
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 753,
    "end": 754
  },
  {
    "type": "Null",
    "value": "null",
    "start": 755,
    "end": 759
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 759,
    "end": 760
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 761,
    "end": 765
  },
  {
    "type": "Identifier",
    "value": "RequiredKeyOnly",
    "start": 766,
    "end": 781
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 781,
    "end": 782
  },
  {
    "type": "Identifier",
    "value": "TKey",
    "start": 782,
    "end": 786
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 787,
    "end": 794
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 795,
    "end": 801
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 801,
    "end": 802
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 803,
    "end": 804
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 805,
    "end": 812
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 813,
    "end": 819
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 819,
    "end": 820
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 821,
    "end": 822
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 823,
    "end": 824
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 825,
    "end": 832
  },
  {
    "type": "Identifier",
    "value": "AnyColumn",
    "start": 833,
    "end": 842
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 842,
    "end": 843
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 843,
    "end": 844
  },
  {
    "type": "Identifier",
    "value": "notNull",
    "start": 845,
    "end": 852
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 852,
    "end": 853
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 854,
    "end": 858
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 858,
    "end": 859
  },
  {
    "type": "Identifier",
    "value": "hasDefault",
    "start": 860,
    "end": 870
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 870,
    "end": 871
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 872,
    "end": 877
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 878,
    "end": 879
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 879,
    "end": 880
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 881,
    "end": 882
  },
  {
    "type": "Identifier",
    "value": "TKey",
    "start": 883,
    "end": 887
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 888,
    "end": 889
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 890,
    "end": 895
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 895,
    "end": 896
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 897,
    "end": 901
  },
  {
    "type": "Identifier",
    "value": "OptionalKeyOnly",
    "start": 902,
    "end": 917
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 917,
    "end": 918
  },
  {
    "type": "Identifier",
    "value": "TKey",
    "start": 918,
    "end": 922
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 923,
    "end": 930
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 931,
    "end": 937
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 937,
    "end": 938
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 939,
    "end": 940
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 941,
    "end": 948
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 949,
    "end": 955
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 955,
    "end": 956
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 957,
    "end": 958
  },
  {
    "type": "Identifier",
    "value": "TKey",
    "start": 959,
    "end": 963
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 964,
    "end": 971
  },
  {
    "type": "Identifier",
    "value": "RequiredKeyOnly",
    "start": 972,
    "end": 987
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 987,
    "end": 988
  },
  {
    "type": "Identifier",
    "value": "TKey",
    "start": 988,
    "end": 992
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 992,
    "end": 993
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 994,
    "end": 995
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 995,
    "end": 996
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 997,
    "end": 998
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 999,
    "end": 1004
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1009,
    "end": 1010
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1011,
    "end": 1012
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1013,
    "end": 1020
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1021,
    "end": 1022
  },
  {
    "type": "Identifier",
    "value": "_",
    "start": 1023,
    "end": 1024
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1024,
    "end": 1025
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1026,
    "end": 1027
  },
  {
    "type": "Identifier",
    "value": "generated",
    "start": 1028,
    "end": 1037
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1037,
    "end": 1038
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1039,
    "end": 1048
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1049,
    "end": 1050
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1051,
    "end": 1052
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1053,
    "end": 1054
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1055,
    "end": 1056
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1056,
    "end": 1057
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1058,
    "end": 1065
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1066,
    "end": 1067
  },
  {
    "type": "Identifier",
    "value": "_",
    "start": 1068,
    "end": 1069
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1069,
    "end": 1070
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1071,
    "end": 1072
  },
  {
    "type": "Identifier",
    "value": "identity",
    "start": 1073,
    "end": 1081
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1081,
    "end": 1082
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1083,
    "end": 1092
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1093,
    "end": 1094
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1095,
    "end": 1096
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1097,
    "end": 1098
  },
  {
    "type": "Identifier",
    "value": "TKey",
    "start": 1099,
    "end": 1103
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1104,
    "end": 1105
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 1106,
    "end": 1111
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1111,
    "end": 1112
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1113,
    "end": 1114
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 1115,
    "end": 1120
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1120,
    "end": 1121
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1122,
    "end": 1131
  },
  {
    "type": "Identifier",
    "value": "TableConfig",
    "start": 1132,
    "end": 1143
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1143,
    "end": 1144
  },
  {
    "type": "Identifier",
    "value": "TColumn",
    "start": 1144,
    "end": 1151
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1152,
    "end": 1159
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 1160,
    "end": 1166
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1167,
    "end": 1168
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 1169,
    "end": 1175
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1175,
    "end": 1176
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1176,
    "end": 1179
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1179,
    "end": 1180
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1180,
    "end": 1181
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1182,
    "end": 1183
  },
  {
    "type": "Identifier",
    "value": "columns",
    "start": 1188,
    "end": 1195
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1195,
    "end": 1196
  },
  {
    "type": "Identifier",
    "value": "Record",
    "start": 1197,
    "end": 1203
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1203,
    "end": 1204
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1204,
    "end": 1210
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1210,
    "end": 1211
  },
  {
    "type": "Identifier",
    "value": "TColumn",
    "start": 1212,
    "end": 1219
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1219,
    "end": 1220
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1220,
    "end": 1221
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1222,
    "end": 1223
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1224,
    "end": 1231
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 1232,
    "end": 1237
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 1238,
    "end": 1243
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1243,
    "end": 1244
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1244,
    "end": 1245
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1246,
    "end": 1253
  },
  {
    "type": "Identifier",
    "value": "TableConfig",
    "start": 1254,
    "end": 1265
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1266,
    "end": 1267
  },
  {
    "type": "Identifier",
    "value": "TableConfig",
    "start": 1268,
    "end": 1279
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1279,
    "end": 1280
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1281,
    "end": 1282
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 1287,
    "end": 1295
  },
  {
    "type": "Identifier",
    "value": "_",
    "start": 1296,
    "end": 1297
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1297,
    "end": 1298
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1299,
    "end": 1300
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 1309,
    "end": 1317
  },
  {
    "type": "Identifier",
    "value": "columns",
    "start": 1318,
    "end": 1325
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1325,
    "end": 1326
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1327,
    "end": 1328
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1328,
    "end": 1329
  },
  {
    "type": "String",
    "value": "'columns'",
    "start": 1329,
    "end": 1338
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1338,
    "end": 1339
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1339,
    "end": 1340
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1345,
    "end": 1346
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1346,
    "end": 1347
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 1352,
    "end": 1360
  },
  {
    "type": "Identifier",
    "value": "$inferInsert",
    "start": 1361,
    "end": 1373
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1373,
    "end": 1374
  },
  {
    "type": "Identifier",
    "value": "InferInsertModel",
    "start": 1375,
    "end": 1391
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1391,
    "end": 1392
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 1392,
    "end": 1397
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1397,
    "end": 1398
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1398,
    "end": 1399
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1399,
    "end": 1400
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1400,
    "end": 1401
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1401,
    "end": 1402
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1403,
    "end": 1404
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1405,
    "end": 1409
  },
  {
    "type": "Identifier",
    "value": "InferModelFromColumns",
    "start": 1410,
    "end": 1431
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1431,
    "end": 1432
  },
  {
    "type": "Identifier",
    "value": "TColumns",
    "start": 1432,
    "end": 1440
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1441,
    "end": 1448
  },
  {
    "type": "Identifier",
    "value": "Record",
    "start": 1449,
    "end": 1455
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1455,
    "end": 1456
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1456,
    "end": 1462
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1462,
    "end": 1463
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 1464,
    "end": 1470
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1470,
    "end": 1471
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1471,
    "end": 1472
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1473,
    "end": 1474
  },
  {
    "type": "Identifier",
    "value": "Simplify",
    "start": 1475,
    "end": 1483
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1483,
    "end": 1484
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1484,
    "end": 1485
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1490,
    "end": 1491
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1491,
    "end": 1494
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 1495,
    "end": 1497
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 1498,
    "end": 1503
  },
  {
    "type": "Identifier",
    "value": "TColumns",
    "start": 1504,
    "end": 1512
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1513,
    "end": 1514
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1515,
    "end": 1521
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 1522,
    "end": 1524
  },
  {
    "type": "Identifier",
    "value": "RequiredKeyOnly",
    "start": 1525,
    "end": 1540
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1540,
    "end": 1541
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1541,
    "end": 1544
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1544,
    "end": 1545
  },
  {
    "type": "Identifier",
    "value": "TColumns",
    "start": 1546,
    "end": 1554
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1554,
    "end": 1555
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1555,
    "end": 1558
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1558,
    "end": 1559
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1559,
    "end": 1560
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1560,
    "end": 1561
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1561,
    "end": 1562
  },
  {
    "type": "Identifier",
    "value": "GetColumnData",
    "start": 1563,
    "end": 1576
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1576,
    "end": 1577
  },
  {
    "type": "Identifier",
    "value": "TColumns",
    "start": 1577,
    "end": 1585
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1585,
    "end": 1586
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1586,
    "end": 1589
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1589,
    "end": 1590
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1590,
    "end": 1591
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1591,
    "end": 1592
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1593,
    "end": 1594
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1595,
    "end": 1596
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1597,
    "end": 1598
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1603,
    "end": 1604
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1604,
    "end": 1607
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 1608,
    "end": 1610
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 1611,
    "end": 1616
  },
  {
    "type": "Identifier",
    "value": "TColumns",
    "start": 1617,
    "end": 1625
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1626,
    "end": 1627
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1628,
    "end": 1634
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 1635,
    "end": 1637
  },
  {
    "type": "Identifier",
    "value": "OptionalKeyOnly",
    "start": 1638,
    "end": 1653
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1653,
    "end": 1654
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1654,
    "end": 1657
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1657,
    "end": 1658
  },
  {
    "type": "Identifier",
    "value": "TColumns",
    "start": 1659,
    "end": 1667
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1667,
    "end": 1668
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1668,
    "end": 1671
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1671,
    "end": 1672
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1672,
    "end": 1673
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1673,
    "end": 1674
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1674,
    "end": 1675
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1675,
    "end": 1676
  },
  {
    "type": "Identifier",
    "value": "GetColumnData",
    "start": 1677,
    "end": 1690
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1690,
    "end": 1691
  },
  {
    "type": "Identifier",
    "value": "TColumns",
    "start": 1691,
    "end": 1699
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1699,
    "end": 1700
  },
  {
    "type": "Identifier",
    "value": "Key",
    "start": 1700,
    "end": 1703
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1703,
    "end": 1704
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1704,
    "end": 1705
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1706,
    "end": 1707
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1708,
    "end": 1717
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1717,
    "end": 1718
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1719,
    "end": 1720
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1720,
    "end": 1721
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1721,
    "end": 1722
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1723,
    "end": 1727
  },
  {
    "type": "Identifier",
    "value": "InferInsertModel",
    "start": 1728,
    "end": 1744
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1744,
    "end": 1745
  },
  {
    "type": "Identifier",
    "value": "TTable",
    "start": 1745,
    "end": 1751
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1752,
    "end": 1759
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 1760,
    "end": 1765
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1765,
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
    "value": "InferModelFromColumns",
    "start": 1769,
    "end": 1790
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1790,
    "end": 1791
  },
  {
    "type": "Identifier",
    "value": "TTable",
    "start": 1791,
    "end": 1797
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1797,
    "end": 1798
  },
  {
    "type": "String",
    "value": "'_'",
    "start": 1798,
    "end": 1801
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1801,
    "end": 1802
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1802,
    "end": 1803
  },
  {
    "type": "String",
    "value": "'columns'",
    "start": 1803,
    "end": 1812
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1812,
    "end": 1813
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1813,
    "end": 1814
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1814,
    "end": 1815
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1816,
    "end": 1820
  },
  {
    "type": "Identifier",
    "value": "SQLiteTableConfig",
    "start": 1821,
    "end": 1838
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1839,
    "end": 1840
  },
  {
    "type": "Identifier",
    "value": "TableConfig",
    "start": 1841,
    "end": 1852
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1852,
    "end": 1853
  },
  {
    "type": "Identifier",
    "value": "SQLiteColumn",
    "start": 1853,
    "end": 1865
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1865,
    "end": 1866
  },
  {
    "type": "Identifier",
    "value": "any",
    "start": 1866,
    "end": 1869
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1869,
    "end": 1870
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1870,
    "end": 1871
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1871,
    "end": 1872
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1873,
    "end": 1880
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 1881,
    "end": 1886
  },
  {
    "type": "Identifier",
    "value": "SQLiteTable",
    "start": 1887,
    "end": 1898
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1898,
    "end": 1899
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1899,
    "end": 1900
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1901,
    "end": 1908
  },
  {
    "type": "Identifier",
    "value": "SQLiteTableConfig",
    "start": 1909,
    "end": 1926
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1927,
    "end": 1928
  },
  {
    "type": "Identifier",
    "value": "SQLiteTableConfig",
    "start": 1929,
    "end": 1946
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1946,
    "end": 1947
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1948,
    "end": 1955
  },
  {
    "type": "Identifier",
    "value": "Table",
    "start": 1956,
    "end": 1961
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1961,
    "end": 1962
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1962,
    "end": 1963
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1963,
    "end": 1964
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1965,
    "end": 1966
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1966,
    "end": 1967
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1968,
    "end": 1975
  },
  {
    "type": "Identifier",
    "value": "abstract",
    "start": 1976,
    "end": 1984
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 1985,
    "end": 1990
  },
  {
    "type": "Identifier",
    "value": "SQLiteColumn",
    "start": 1991,
    "end": 2003
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2003,
    "end": 2004
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2004,
    "end": 2005
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2006,
    "end": 2013
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 2014,
    "end": 2030
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2031,
    "end": 2032
  },
  {
    "type": "Identifier",
    "value": "ColumnBaseConfig",
    "start": 2033,
    "end": 2049
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2049,
    "end": 2050
  },
  {
    "type": "Identifier",
    "value": "TTypeConfig",
    "start": 2051,
    "end": 2062
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2063,
    "end": 2070
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 2071,
    "end": 2077
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2078,
    "end": 2079
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2080,
    "end": 2081
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2081,
    "end": 2082
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2082,
    "end": 2083
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2088,
    "end": 2095
  },
  {
    "type": "Identifier",
    "value": "Column",
    "start": 2096,
    "end": 2102
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2102,
    "end": 2103
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2103,
    "end": 2104
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2104,
    "end": 2105
  },
  {
    "type": "Identifier",
    "value": "TTypeConfig",
    "start": 2106,
    "end": 2117
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 2118,
    "end": 2119
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2120,
    "end": 2121
  },
  {
    "type": "Identifier",
    "value": "dialect",
    "start": 2122,
    "end": 2129
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2129,
    "end": 2130
  },
  {
    "type": "String",
    "value": "'sqlite'",
    "start": 2131,
    "end": 2139
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2140,
    "end": 2141
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2141,
    "end": 2142
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2143,
    "end": 2144
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 2149,
    "end": 2157
  },
  {
    "type": "Identifier",
    "value": "table",
    "start": 2158,
    "end": 2163
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2163,
    "end": 2164
  },
  {
    "type": "Identifier",
    "value": "SQLiteTable",
    "start": 2165,
    "end": 2176
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2176,
    "end": 2177
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2178,
    "end": 2179
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 2180,
    "end": 2186
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2187,
    "end": 2192
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2193,
    "end": 2194
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2194,
    "end": 2195
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2196,
    "end": 2197
  },
  {
    "type": "Identifier",
    "value": "SQLiteTable",
    "start": 2197,
    "end": 2208
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2208,
    "end": 2209
  },
  {
    "type": "String",
    "value": "\"$inferInsert\"",
    "start": 2209,
    "end": 2223
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2223,
    "end": 2224
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2224,
    "end": 2225
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2226,
    "end": 2227
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 2228,
    "end": 2229
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2229,
    "end": 2230
  }
]
```
