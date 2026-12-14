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
        "name": "SetAt",
        "optional": false,
        "typeAnnotation": null,
        "start": 5,
        "end": 10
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
              "start": 11,
              "end": 12
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 11,
            "end": 12
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 14,
              "end": 15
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
                  "start": 30,
                  "end": 31
                },
                "typeArguments": null,
                "start": 30,
                "end": 31
              },
              "start": 24,
              "end": 31
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 14,
            "end": 31
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "V",
              "optional": false,
              "typeAnnotation": null,
              "start": 33,
              "end": 34
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 33,
            "end": 34
          }
        ],
        "start": 10,
        "end": 35
      },
      "typeAnnotation": {
        "type": "TSMappedType",
        "key": {
          "type": "Identifier",
          "decorators": [],
          "name": "P",
          "optional": false,
          "typeAnnotation": null,
          "start": 41,
          "end": 42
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
              "start": 52,
              "end": 53
            },
            "typeArguments": null,
            "start": 52,
            "end": 53
          },
          "start": 46,
          "end": 53
        },
        "nameType": null,
        "typeAnnotation": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "P",
              "optional": false,
              "typeAnnotation": null,
              "start": 56,
              "end": 57
            },
            "typeArguments": null,
            "start": 56,
            "end": 57
          },
          "extendsType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 66,
              "end": 67
            },
            "typeArguments": null,
            "start": 66,
            "end": 67
          },
          "trueType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "V",
              "optional": false,
              "typeAnnotation": null,
              "start": 70,
              "end": 71
            },
            "typeArguments": null,
            "start": 70,
            "end": 71
          },
          "falseType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 74,
                "end": 75
              },
              "typeArguments": null,
              "start": 74,
              "end": 75
            },
            "indexType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "P",
                "optional": false,
                "typeAnnotation": null,
                "start": 76,
                "end": 77
              },
              "typeArguments": null,
              "start": 76,
              "end": 77
            },
            "start": 74,
            "end": 78
          },
          "start": 56,
          "end": 78
        },
        "optional": false,
        "readonly": null,
        "start": 38,
        "end": 80
      },
      "declare": false,
      "start": 0,
      "end": 81
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SetWide",
        "optional": false,
        "typeAnnotation": null,
        "start": 87,
        "end": 94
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
              "start": 95,
              "end": 96
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 95,
            "end": 96
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "K",
              "optional": false,
              "typeAnnotation": null,
              "start": 98,
              "end": 99
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 108,
              "end": 114
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 98,
            "end": 114
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "V",
              "optional": false,
              "typeAnnotation": null,
              "start": 116,
              "end": 117
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 116,
            "end": 117
          }
        ],
        "start": 94,
        "end": 118
      },
      "typeAnnotation": {
        "type": "TSMappedType",
        "key": {
          "type": "Identifier",
          "decorators": [],
          "name": "P",
          "optional": false,
          "typeAnnotation": null,
          "start": 124,
          "end": 125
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
              "start": 135,
              "end": 136
            },
            "typeArguments": null,
            "start": 135,
            "end": 136
          },
          "start": 129,
          "end": 136
        },
        "nameType": null,
        "typeAnnotation": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "P",
              "optional": false,
              "typeAnnotation": null,
              "start": 139,
              "end": 140
            },
            "typeArguments": null,
            "start": 139,
            "end": 140
          },
          "extendsType": {
            "type": "TSTemplateLiteralType",
            "quasis": [
              {
                "type": "TemplateElement",
                "value": {
                  "raw": "",
                  "cooked": ""
                },
                "tail": false,
                "start": 149,
                "end": 152
              },
              {
                "type": "TemplateElement",
                "value": {
                  "raw": "",
                  "cooked": ""
                },
                "tail": true,
                "start": 153,
                "end": 155
              }
            ],
            "types": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 152,
                  "end": 153
                },
                "typeArguments": null,
                "start": 152,
                "end": 153
              }
            ],
            "start": 149,
            "end": 155
          },
          "trueType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "V",
              "optional": false,
              "typeAnnotation": null,
              "start": 158,
              "end": 159
            },
            "typeArguments": null,
            "start": 158,
            "end": 159
          },
          "falseType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 162,
                "end": 163
              },
              "typeArguments": null,
              "start": 162,
              "end": 163
            },
            "indexType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "P",
                "optional": false,
                "typeAnnotation": null,
                "start": 164,
                "end": 165
              },
              "typeArguments": null,
              "start": 164,
              "end": 165
            },
            "start": 162,
            "end": 166
          },
          "start": 139,
          "end": 166
        },
        "optional": false,
        "readonly": null,
        "start": 121,
        "end": 168
      },
      "declare": false,
      "start": 82,
      "end": 169
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SetSelf",
        "optional": false,
        "typeAnnotation": null,
        "start": 175,
        "end": 182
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
              "start": 183,
              "end": 184
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 183,
            "end": 184
          },
          {
            "type": "TSTypeParameter",
            "name": {
              "type": "Identifier",
              "decorators": [],
              "name": "V",
              "optional": false,
              "typeAnnotation": null,
              "start": 186,
              "end": 187
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 186,
            "end": 187
          }
        ],
        "start": 182,
        "end": 188
      },
      "typeAnnotation": {
        "type": "TSMappedType",
        "key": {
          "type": "Identifier",
          "decorators": [],
          "name": "P",
          "optional": false,
          "typeAnnotation": null,
          "start": 194,
          "end": 195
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
              "start": 205,
              "end": 206
            },
            "typeArguments": null,
            "start": 205,
            "end": 206
          },
          "start": 199,
          "end": 206
        },
        "nameType": null,
        "typeAnnotation": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "P",
              "optional": false,
              "typeAnnotation": null,
              "start": 209,
              "end": 210
            },
            "typeArguments": null,
            "start": 209,
            "end": 210
          },
          "extendsType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "Exclude",
              "optional": false,
              "typeAnnotation": null,
              "start": 219,
              "end": 226
            },
            "typeArguments": {
              "type": "TSTypeParameterInstantiation",
              "params": [
                {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "P",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 227,
                    "end": 228
                  },
                  "typeArguments": null,
                  "start": 227,
                  "end": 228
                },
                {
                  "type": "TSLiteralType",
                  "literal": {
                    "type": "Literal",
                    "value": "0",
                    "raw": "\"0\"",
                    "start": 230,
                    "end": 233
                  },
                  "start": 230,
                  "end": 233
                }
              ],
              "start": 226,
              "end": 234
            },
            "start": 219,
            "end": 234
          },
          "trueType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "V",
              "optional": false,
              "typeAnnotation": null,
              "start": 237,
              "end": 238
            },
            "typeArguments": null,
            "start": 237,
            "end": 238
          },
          "falseType": {
            "type": "TSIndexedAccessType",
            "objectType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "T",
                "optional": false,
                "typeAnnotation": null,
                "start": 241,
                "end": 242
              },
              "typeArguments": null,
              "start": 241,
              "end": 242
            },
            "indexType": {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "P",
                "optional": false,
                "typeAnnotation": null,
                "start": 243,
                "end": 244
              },
              "typeArguments": null,
              "start": 243,
              "end": 244
            },
            "start": 241,
            "end": 245
          },
          "start": 209,
          "end": 245
        },
        "optional": false,
        "readonly": null,
        "start": 191,
        "end": 247
      },
      "declare": false,
      "start": 170,
      "end": 248
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Pair",
        "optional": false,
        "typeAnnotation": null,
        "start": 254,
        "end": 258
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTupleType",
        "elementTypes": [
          {
            "type": "TSStringKeyword",
            "start": 262,
            "end": 268
          },
          {
            "type": "TSNumberKeyword",
            "start": 270,
            "end": 276
          }
        ],
        "start": 261,
        "end": 277
      },
      "declare": false,
      "start": 249,
      "end": 278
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
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 298,
                  "end": 303
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Pair",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 304,
                        "end": 308
                      },
                      "typeArguments": null,
                      "start": 304,
                      "end": 308
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "1",
                        "raw": "\"1\"",
                        "start": 310,
                        "end": 313
                      },
                      "start": 310,
                      "end": 313
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 315,
                      "end": 322
                    }
                  ],
                  "start": 303,
                  "end": 323
                },
                "start": 298,
                "end": 323
              },
              "start": 296,
              "end": 323
            },
            "start": 294,
            "end": 323
          },
          "init": null,
          "definite": false,
          "start": 294,
          "end": 323
        }
      ],
      "declare": true,
      "start": 280,
      "end": 324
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
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSStringKeyword",
                    "start": 335,
                    "end": 341
                  },
                  {
                    "type": "TSBooleanKeyword",
                    "start": 343,
                    "end": 350
                  }
                ],
                "start": 334,
                "end": 351
              },
              "start": 332,
              "end": 351
            },
            "start": 331,
            "end": 351
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "s1",
            "optional": false,
            "typeAnnotation": null,
            "start": 354,
            "end": 356
          },
          "definite": false,
          "start": 331,
          "end": 356
        }
      ],
      "declare": false,
      "start": 325,
      "end": 357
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
                "type": "TSTupleType",
                "elementTypes": [
                  {
                    "type": "TSBooleanKeyword",
                    "start": 368,
                    "end": 375
                  },
                  {
                    "type": "TSNumberKeyword",
                    "start": 377,
                    "end": 383
                  }
                ],
                "start": 367,
                "end": 384
              },
              "start": 365,
              "end": 384
            },
            "start": 364,
            "end": 384
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "s1",
            "optional": false,
            "typeAnnotation": null,
            "start": 387,
            "end": 389
          },
          "definite": false,
          "start": 364,
          "end": 389
        }
      ],
      "declare": false,
      "start": 358,
      "end": 390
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
            "name": "s0",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 410,
                  "end": 415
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
                            "type": "TSStringKeyword",
                            "start": 426,
                            "end": 432
                          },
                          {
                            "type": "TSNumberKeyword",
                            "start": 434,
                            "end": 440
                          }
                        ],
                        "start": 425,
                        "end": 441
                      },
                      "start": 416,
                      "end": 441
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "0",
                        "raw": "\"0\"",
                        "start": 443,
                        "end": 446
                      },
                      "start": 443,
                      "end": 446
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 448,
                      "end": 455
                    }
                  ],
                  "start": 415,
                  "end": 456
                },
                "start": 410,
                "end": 456
              },
              "start": 408,
              "end": 456
            },
            "start": 406,
            "end": 456
          },
          "init": null,
          "definite": false,
          "start": 406,
          "end": 456
        }
      ],
      "declare": true,
      "start": 392,
      "end": 457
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
                "type": "TSNeverKeyword",
                "start": 467,
                "end": 472
              },
              "start": 465,
              "end": 472
            },
            "start": 464,
            "end": 472
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "s0",
            "optional": false,
            "typeAnnotation": null,
            "start": 475,
            "end": 477
          },
          "definite": false,
          "start": 464,
          "end": 477
        }
      ],
      "declare": false,
      "start": 458,
      "end": 478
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
            "name": "sLen",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 500,
                  "end": 505
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Pair",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 506,
                        "end": 510
                      },
                      "typeArguments": null,
                      "start": 506,
                      "end": 510
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "length",
                        "raw": "\"length\"",
                        "start": 512,
                        "end": 520
                      },
                      "start": 512,
                      "end": 520
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 522,
                      "end": 529
                    }
                  ],
                  "start": 505,
                  "end": 530
                },
                "start": 500,
                "end": 530
              },
              "start": 498,
              "end": 530
            },
            "start": 494,
            "end": 530
          },
          "init": null,
          "definite": false,
          "start": 494,
          "end": 530
        }
      ],
      "declare": true,
      "start": 480,
      "end": 531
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
                "start": 541,
                "end": 546
              },
              "start": 539,
              "end": 546
            },
            "start": 538,
            "end": 546
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sLen",
            "optional": false,
            "typeAnnotation": null,
            "start": 549,
            "end": 553
          },
          "definite": false,
          "start": 538,
          "end": 553
        }
      ],
      "declare": false,
      "start": 532,
      "end": 554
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
            "name": "sUnion",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 578,
                  "end": 583
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Pair",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 584,
                        "end": 588
                      },
                      "typeArguments": null,
                      "start": 584,
                      "end": 588
                    },
                    {
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "0",
                            "raw": "\"0\"",
                            "start": 590,
                            "end": 593
                          },
                          "start": 590,
                          "end": 593
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "1",
                            "raw": "\"1\"",
                            "start": 596,
                            "end": 599
                          },
                          "start": 596,
                          "end": 599
                        }
                      ],
                      "start": 590,
                      "end": 599
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 601,
                      "end": 608
                    }
                  ],
                  "start": 583,
                  "end": 609
                },
                "start": 578,
                "end": 609
              },
              "start": 576,
              "end": 609
            },
            "start": 570,
            "end": 609
          },
          "init": null,
          "definite": false,
          "start": 570,
          "end": 609
        }
      ],
      "declare": true,
      "start": 556,
      "end": 610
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
                "type": "TSNeverKeyword",
                "start": 620,
                "end": 625
              },
              "start": 618,
              "end": 625
            },
            "start": 617,
            "end": 625
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sUnion",
            "optional": false,
            "typeAnnotation": null,
            "start": 628,
            "end": 634
          },
          "definite": false,
          "start": 617,
          "end": 634
        }
      ],
      "declare": false,
      "start": 611,
      "end": 635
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
            "name": "sNum",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 657,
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
                        "name": "Pair",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 663,
                        "end": 667
                      },
                      "typeArguments": null,
                      "start": 663,
                      "end": 667
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": 1,
                        "raw": "1",
                        "start": 669,
                        "end": 670
                      },
                      "start": 669,
                      "end": 670
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 672,
                      "end": 679
                    }
                  ],
                  "start": 662,
                  "end": 680
                },
                "start": 657,
                "end": 680
              },
              "start": 655,
              "end": 680
            },
            "start": 651,
            "end": 680
          },
          "init": null,
          "definite": false,
          "start": 651,
          "end": 680
        }
      ],
      "declare": true,
      "start": 637,
      "end": 681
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
                "start": 691,
                "end": 696
              },
              "start": 689,
              "end": 696
            },
            "start": 688,
            "end": 696
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sNum",
            "optional": false,
            "typeAnnotation": null,
            "start": 699,
            "end": 703
          },
          "definite": false,
          "start": 688,
          "end": 703
        }
      ],
      "declare": false,
      "start": 682,
      "end": 704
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
            "name": "sOpt",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 726,
                  "end": 731
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 733,
                          "end": 739
                        },
                        {
                          "type": "TSOptionalType",
                          "typeAnnotation": {
                            "type": "TSNumberKeyword",
                            "start": 741,
                            "end": 747
                          },
                          "start": 741,
                          "end": 748
                        }
                      ],
                      "start": 732,
                      "end": 749
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "0",
                        "raw": "\"0\"",
                        "start": 751,
                        "end": 754
                      },
                      "start": 751,
                      "end": 754
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 756,
                      "end": 763
                    }
                  ],
                  "start": 731,
                  "end": 764
                },
                "start": 726,
                "end": 764
              },
              "start": 724,
              "end": 764
            },
            "start": 720,
            "end": 764
          },
          "init": null,
          "definite": false,
          "start": 720,
          "end": 764
        }
      ],
      "declare": true,
      "start": 706,
      "end": 765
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
                "type": "TSNeverKeyword",
                "start": 775,
                "end": 780
              },
              "start": 773,
              "end": 780
            },
            "start": 772,
            "end": 780
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sOpt",
            "optional": false,
            "typeAnnotation": null,
            "start": 783,
            "end": 787
          },
          "definite": false,
          "start": 772,
          "end": 787
        }
      ],
      "declare": false,
      "start": 766,
      "end": 788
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
            "name": "sWide",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetWide",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 811,
                  "end": 818
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Pair",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 819,
                        "end": 823
                      },
                      "typeArguments": null,
                      "start": 819,
                      "end": 823
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "1",
                        "raw": "\"1\"",
                        "start": 825,
                        "end": 828
                      },
                      "start": 825,
                      "end": 828
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 830,
                      "end": 837
                    }
                  ],
                  "start": 818,
                  "end": 838
                },
                "start": 811,
                "end": 838
              },
              "start": 809,
              "end": 838
            },
            "start": 804,
            "end": 838
          },
          "init": null,
          "definite": false,
          "start": 804,
          "end": 838
        }
      ],
      "declare": true,
      "start": 790,
      "end": 839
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
                "type": "TSNeverKeyword",
                "start": 849,
                "end": 854
              },
              "start": 847,
              "end": 854
            },
            "start": 846,
            "end": 854
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sWide",
            "optional": false,
            "typeAnnotation": null,
            "start": 857,
            "end": 862
          },
          "definite": false,
          "start": 846,
          "end": 862
        }
      ],
      "declare": false,
      "start": 840,
      "end": 863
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
            "name": "sSelf",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetSelf",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 886,
                  "end": 893
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Pair",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 894,
                        "end": 898
                      },
                      "typeArguments": null,
                      "start": 894,
                      "end": 898
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 900,
                      "end": 907
                    }
                  ],
                  "start": 893,
                  "end": 908
                },
                "start": 886,
                "end": 908
              },
              "start": 884,
              "end": 908
            },
            "start": 879,
            "end": 908
          },
          "init": null,
          "definite": false,
          "start": 879,
          "end": 908
        }
      ],
      "declare": true,
      "start": 865,
      "end": 909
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
                "type": "TSNeverKeyword",
                "start": 919,
                "end": 924
              },
              "start": 917,
              "end": 924
            },
            "start": 916,
            "end": 924
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sSelf",
            "optional": false,
            "typeAnnotation": null,
            "start": 927,
            "end": 932
          },
          "definite": false,
          "start": 916,
          "end": 932
        }
      ],
      "declare": false,
      "start": 910,
      "end": 933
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
            "name": "sOut",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetWide",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 955,
                  "end": 962
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Pair",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 963,
                        "end": 967
                      },
                      "typeArguments": null,
                      "start": 963,
                      "end": 967
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "7",
                        "raw": "\"7\"",
                        "start": 969,
                        "end": 972
                      },
                      "start": 969,
                      "end": 972
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 974,
                      "end": 981
                    }
                  ],
                  "start": 962,
                  "end": 982
                },
                "start": 955,
                "end": 982
              },
              "start": 953,
              "end": 982
            },
            "start": 949,
            "end": 982
          },
          "init": null,
          "definite": false,
          "start": 949,
          "end": 982
        }
      ],
      "declare": true,
      "start": 935,
      "end": 983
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
                "type": "TSNeverKeyword",
                "start": 993,
                "end": 998
              },
              "start": 991,
              "end": 998
            },
            "start": 990,
            "end": 998
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sOut",
            "optional": false,
            "typeAnnotation": null,
            "start": 1001,
            "end": 1005
          },
          "definite": false,
          "start": 990,
          "end": 1005
        }
      ],
      "declare": false,
      "start": 984,
      "end": 1006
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
            "name": "sNested",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1031,
                  "end": 1036
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSTupleType",
                          "elementTypes": [
                            {
                              "type": "TSStringKeyword",
                              "start": 1039,
                              "end": 1045
                            }
                          ],
                          "start": 1038,
                          "end": 1046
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
                                "name": "a",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 1050,
                                "end": 1051
                              },
                              "typeAnnotation": {
                                "type": "TSTypeAnnotation",
                                "typeAnnotation": {
                                  "type": "TSNumberKeyword",
                                  "start": 1053,
                                  "end": 1059
                                },
                                "start": 1051,
                                "end": 1059
                              },
                              "accessibility": null,
                              "static": false,
                              "start": 1050,
                              "end": 1059
                            }
                          ],
                          "start": 1048,
                          "end": 1061
                        }
                      ],
                      "start": 1037,
                      "end": 1062
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "0",
                        "raw": "\"0\"",
                        "start": 1064,
                        "end": 1067
                      },
                      "start": 1064,
                      "end": 1067
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 1069,
                      "end": 1076
                    }
                  ],
                  "start": 1036,
                  "end": 1077
                },
                "start": 1031,
                "end": 1077
              },
              "start": 1029,
              "end": 1077
            },
            "start": 1022,
            "end": 1077
          },
          "init": null,
          "definite": false,
          "start": 1022,
          "end": 1077
        }
      ],
      "declare": true,
      "start": 1008,
      "end": 1078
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
                "type": "TSNeverKeyword",
                "start": 1088,
                "end": 1093
              },
              "start": 1086,
              "end": 1093
            },
            "start": 1085,
            "end": 1093
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sNested",
            "optional": false,
            "typeAnnotation": null,
            "start": 1096,
            "end": 1103
          },
          "definite": false,
          "start": 1085,
          "end": 1103
        }
      ],
      "declare": false,
      "start": 1079,
      "end": 1104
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
            "name": "sErr",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "SetAt",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1126,
                  "end": 1131
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSStringKeyword",
                          "start": 1133,
                          "end": 1139
                        },
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Array",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1141,
                            "end": 1146
                          },
                          "typeArguments": null,
                          "start": 1141,
                          "end": 1146
                        }
                      ],
                      "start": 1132,
                      "end": 1147
                    },
                    {
                      "type": "TSLiteralType",
                      "literal": {
                        "type": "Literal",
                        "value": "0",
                        "raw": "\"0\"",
                        "start": 1149,
                        "end": 1152
                      },
                      "start": 1149,
                      "end": 1152
                    },
                    {
                      "type": "TSBooleanKeyword",
                      "start": 1154,
                      "end": 1161
                    }
                  ],
                  "start": 1131,
                  "end": 1162
                },
                "start": 1126,
                "end": 1162
              },
              "start": 1124,
              "end": 1162
            },
            "start": 1120,
            "end": 1162
          },
          "init": null,
          "definite": false,
          "start": 1120,
          "end": 1162
        }
      ],
      "declare": true,
      "start": 1106,
      "end": 1163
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
                "type": "TSNeverKeyword",
                "start": 1173,
                "end": 1178
              },
              "start": 1171,
              "end": 1178
            },
            "start": 1170,
            "end": 1178
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "sErr",
            "optional": false,
            "typeAnnotation": null,
            "start": 1181,
            "end": 1185
          },
          "definite": false,
          "start": 1170,
          "end": 1185
        }
      ],
      "declare": false,
      "start": 1164,
      "end": 1186
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 1186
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
    "value": "SetAt",
    "start": 5,
    "end": 10
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 10,
    "end": 11
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 11,
    "end": 12
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 14,
    "end": 15
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 16,
    "end": 23
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 24,
    "end": 29
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 30,
    "end": 31
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 31,
    "end": 32
  },
  {
    "type": "Identifier",
    "value": "V",
    "start": 33,
    "end": 34
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 34,
    "end": 35
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 36,
    "end": 37
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 38,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 40,
    "end": 41
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 41,
    "end": 42
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 43,
    "end": 45
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 46,
    "end": 51
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 52,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 53,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 54,
    "end": 55
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 56,
    "end": 57
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 58,
    "end": 65
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 66,
    "end": 67
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 68,
    "end": 69
  },
  {
    "type": "Identifier",
    "value": "V",
    "start": 70,
    "end": 71
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 72,
    "end": 73
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 74,
    "end": 75
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 75,
    "end": 76
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 76,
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
    "value": "}",
    "start": 79,
    "end": 80
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 80,
    "end": 81
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 82,
    "end": 86
  },
  {
    "type": "Identifier",
    "value": "SetWide",
    "start": 87,
    "end": 94
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 94,
    "end": 95
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 95,
    "end": 96
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 96,
    "end": 97
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 98,
    "end": 99
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 100,
    "end": 107
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 108,
    "end": 114
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 114,
    "end": 115
  },
  {
    "type": "Identifier",
    "value": "V",
    "start": 116,
    "end": 117
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 117,
    "end": 118
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 119,
    "end": 120
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 121,
    "end": 122
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 123,
    "end": 124
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 124,
    "end": 125
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 126,
    "end": 128
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 129,
    "end": 134
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 135,
    "end": 136
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 136,
    "end": 137
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 137,
    "end": 138
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 139,
    "end": 140
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 141,
    "end": 148
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 149,
    "end": 152
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 152,
    "end": 153
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 153,
    "end": 155
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 156,
    "end": 157
  },
  {
    "type": "Identifier",
    "value": "V",
    "start": 158,
    "end": 159
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 160,
    "end": 161
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 162,
    "end": 163
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 163,
    "end": 164
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 164,
    "end": 165
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 165,
    "end": 166
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 167,
    "end": 168
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 168,
    "end": 169
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 170,
    "end": 174
  },
  {
    "type": "Identifier",
    "value": "SetSelf",
    "start": 175,
    "end": 182
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 182,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 183,
    "end": 184
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 184,
    "end": 185
  },
  {
    "type": "Identifier",
    "value": "V",
    "start": 186,
    "end": 187
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 187,
    "end": 188
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 189,
    "end": 190
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 191,
    "end": 192
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 193,
    "end": 194
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 194,
    "end": 195
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 196,
    "end": 198
  },
  {
    "type": "Identifier",
    "value": "keyof",
    "start": 199,
    "end": 204
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 205,
    "end": 206
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 206,
    "end": 207
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 207,
    "end": 208
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 209,
    "end": 210
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 211,
    "end": 218
  },
  {
    "type": "Identifier",
    "value": "Exclude",
    "start": 219,
    "end": 226
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 226,
    "end": 227
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 227,
    "end": 228
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 228,
    "end": 229
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 230,
    "end": 233
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 233,
    "end": 234
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 235,
    "end": 236
  },
  {
    "type": "Identifier",
    "value": "V",
    "start": 237,
    "end": 238
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 239,
    "end": 240
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 241,
    "end": 242
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 242,
    "end": 243
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 243,
    "end": 244
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 244,
    "end": 245
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 246,
    "end": 247
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 247,
    "end": 248
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 249,
    "end": 253
  },
  {
    "type": "Identifier",
    "value": "Pair",
    "start": 254,
    "end": 258
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 259,
    "end": 260
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 261,
    "end": 262
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 262,
    "end": 268
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 268,
    "end": 269
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 270,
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
    "value": ";",
    "start": 277,
    "end": 278
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 280,
    "end": 287
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 288,
    "end": 293
  },
  {
    "type": "Identifier",
    "value": "s1",
    "start": 294,
    "end": 296
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 296,
    "end": 297
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 298,
    "end": 303
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 303,
    "end": 304
  },
  {
    "type": "Identifier",
    "value": "Pair",
    "start": 304,
    "end": 308
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 308,
    "end": 309
  },
  {
    "type": "String",
    "value": "\"1\"",
    "start": 310,
    "end": 313
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 313,
    "end": 314
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 315,
    "end": 322
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 322,
    "end": 323
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 323,
    "end": 324
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 325,
    "end": 330
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 331,
    "end": 332
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 332,
    "end": 333
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 334,
    "end": 335
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 335,
    "end": 341
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 341,
    "end": 342
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 343,
    "end": 350
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 350,
    "end": 351
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 352,
    "end": 353
  },
  {
    "type": "Identifier",
    "value": "s1",
    "start": 354,
    "end": 356
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 356,
    "end": 357
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 358,
    "end": 363
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 364,
    "end": 365
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 365,
    "end": 366
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 367,
    "end": 368
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 368,
    "end": 375
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 375,
    "end": 376
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 377,
    "end": 383
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 383,
    "end": 384
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 385,
    "end": 386
  },
  {
    "type": "Identifier",
    "value": "s1",
    "start": 387,
    "end": 389
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 389,
    "end": 390
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 392,
    "end": 399
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 400,
    "end": 405
  },
  {
    "type": "Identifier",
    "value": "s0",
    "start": 406,
    "end": 408
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 408,
    "end": 409
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 410,
    "end": 415
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 415,
    "end": 416
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 416,
    "end": 424
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 425,
    "end": 426
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 426,
    "end": 432
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 432,
    "end": 433
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 434,
    "end": 440
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 440,
    "end": 441
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 441,
    "end": 442
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 443,
    "end": 446
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 446,
    "end": 447
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 448,
    "end": 455
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 455,
    "end": 456
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 456,
    "end": 457
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 458,
    "end": 463
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 464,
    "end": 465
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 465,
    "end": 466
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 467,
    "end": 472
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 473,
    "end": 474
  },
  {
    "type": "Identifier",
    "value": "s0",
    "start": 475,
    "end": 477
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 477,
    "end": 478
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 480,
    "end": 487
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 488,
    "end": 493
  },
  {
    "type": "Identifier",
    "value": "sLen",
    "start": 494,
    "end": 498
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 498,
    "end": 499
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 500,
    "end": 505
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 505,
    "end": 506
  },
  {
    "type": "Identifier",
    "value": "Pair",
    "start": 506,
    "end": 510
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 510,
    "end": 511
  },
  {
    "type": "String",
    "value": "\"length\"",
    "start": 512,
    "end": 520
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 520,
    "end": 521
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 522,
    "end": 529
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 529,
    "end": 530
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 530,
    "end": 531
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 532,
    "end": 537
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 538,
    "end": 539
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 539,
    "end": 540
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 541,
    "end": 546
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 547,
    "end": 548
  },
  {
    "type": "Identifier",
    "value": "sLen",
    "start": 549,
    "end": 553
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 553,
    "end": 554
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 556,
    "end": 563
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 564,
    "end": 569
  },
  {
    "type": "Identifier",
    "value": "sUnion",
    "start": 570,
    "end": 576
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 576,
    "end": 577
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 578,
    "end": 583
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 583,
    "end": 584
  },
  {
    "type": "Identifier",
    "value": "Pair",
    "start": 584,
    "end": 588
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 588,
    "end": 589
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 590,
    "end": 593
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 594,
    "end": 595
  },
  {
    "type": "String",
    "value": "\"1\"",
    "start": 596,
    "end": 599
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 599,
    "end": 600
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 601,
    "end": 608
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 608,
    "end": 609
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 609,
    "end": 610
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 611,
    "end": 616
  },
  {
    "type": "Identifier",
    "value": "e",
    "start": 617,
    "end": 618
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 618,
    "end": 619
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 620,
    "end": 625
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 626,
    "end": 627
  },
  {
    "type": "Identifier",
    "value": "sUnion",
    "start": 628,
    "end": 634
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 634,
    "end": 635
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 637,
    "end": 644
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 645,
    "end": 650
  },
  {
    "type": "Identifier",
    "value": "sNum",
    "start": 651,
    "end": 655
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 655,
    "end": 656
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 657,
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
    "value": "Pair",
    "start": 663,
    "end": 667
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 667,
    "end": 668
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 669,
    "end": 670
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 670,
    "end": 671
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 672,
    "end": 679
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 679,
    "end": 680
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 680,
    "end": 681
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 682,
    "end": 687
  },
  {
    "type": "Identifier",
    "value": "f",
    "start": 688,
    "end": 689
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 689,
    "end": 690
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 691,
    "end": 696
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 697,
    "end": 698
  },
  {
    "type": "Identifier",
    "value": "sNum",
    "start": 699,
    "end": 703
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 703,
    "end": 704
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 706,
    "end": 713
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 714,
    "end": 719
  },
  {
    "type": "Identifier",
    "value": "sOpt",
    "start": 720,
    "end": 724
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 724,
    "end": 725
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 726,
    "end": 731
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 731,
    "end": 732
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 732,
    "end": 733
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 733,
    "end": 739
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 739,
    "end": 740
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 741,
    "end": 747
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 747,
    "end": 748
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 748,
    "end": 749
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 749,
    "end": 750
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 751,
    "end": 754
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 754,
    "end": 755
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 756,
    "end": 763
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 763,
    "end": 764
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 764,
    "end": 765
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 766,
    "end": 771
  },
  {
    "type": "Identifier",
    "value": "g",
    "start": 772,
    "end": 773
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 773,
    "end": 774
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 775,
    "end": 780
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 781,
    "end": 782
  },
  {
    "type": "Identifier",
    "value": "sOpt",
    "start": 783,
    "end": 787
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 787,
    "end": 788
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 790,
    "end": 797
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 798,
    "end": 803
  },
  {
    "type": "Identifier",
    "value": "sWide",
    "start": 804,
    "end": 809
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 809,
    "end": 810
  },
  {
    "type": "Identifier",
    "value": "SetWide",
    "start": 811,
    "end": 818
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 818,
    "end": 819
  },
  {
    "type": "Identifier",
    "value": "Pair",
    "start": 819,
    "end": 823
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 823,
    "end": 824
  },
  {
    "type": "String",
    "value": "\"1\"",
    "start": 825,
    "end": 828
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 828,
    "end": 829
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 830,
    "end": 837
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 837,
    "end": 838
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 838,
    "end": 839
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 840,
    "end": 845
  },
  {
    "type": "Identifier",
    "value": "h",
    "start": 846,
    "end": 847
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 847,
    "end": 848
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 849,
    "end": 854
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 855,
    "end": 856
  },
  {
    "type": "Identifier",
    "value": "sWide",
    "start": 857,
    "end": 862
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 862,
    "end": 863
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 865,
    "end": 872
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 873,
    "end": 878
  },
  {
    "type": "Identifier",
    "value": "sSelf",
    "start": 879,
    "end": 884
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 884,
    "end": 885
  },
  {
    "type": "Identifier",
    "value": "SetSelf",
    "start": 886,
    "end": 893
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 893,
    "end": 894
  },
  {
    "type": "Identifier",
    "value": "Pair",
    "start": 894,
    "end": 898
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 898,
    "end": 899
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 900,
    "end": 907
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 907,
    "end": 908
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 908,
    "end": 909
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 910,
    "end": 915
  },
  {
    "type": "Identifier",
    "value": "i",
    "start": 916,
    "end": 917
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 917,
    "end": 918
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 919,
    "end": 924
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 925,
    "end": 926
  },
  {
    "type": "Identifier",
    "value": "sSelf",
    "start": 927,
    "end": 932
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 932,
    "end": 933
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 935,
    "end": 942
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 943,
    "end": 948
  },
  {
    "type": "Identifier",
    "value": "sOut",
    "start": 949,
    "end": 953
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 953,
    "end": 954
  },
  {
    "type": "Identifier",
    "value": "SetWide",
    "start": 955,
    "end": 962
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 962,
    "end": 963
  },
  {
    "type": "Identifier",
    "value": "Pair",
    "start": 963,
    "end": 967
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 967,
    "end": 968
  },
  {
    "type": "String",
    "value": "\"7\"",
    "start": 969,
    "end": 972
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 972,
    "end": 973
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 974,
    "end": 981
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 981,
    "end": 982
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 982,
    "end": 983
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 984,
    "end": 989
  },
  {
    "type": "Identifier",
    "value": "j",
    "start": 990,
    "end": 991
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 991,
    "end": 992
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 993,
    "end": 998
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 999,
    "end": 1000
  },
  {
    "type": "Identifier",
    "value": "sOut",
    "start": 1001,
    "end": 1005
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1005,
    "end": 1006
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1008,
    "end": 1015
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1016,
    "end": 1021
  },
  {
    "type": "Identifier",
    "value": "sNested",
    "start": 1022,
    "end": 1029
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1029,
    "end": 1030
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 1031,
    "end": 1036
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1036,
    "end": 1037
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1037,
    "end": 1038
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1038,
    "end": 1039
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1039,
    "end": 1045
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1045,
    "end": 1046
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1046,
    "end": 1047
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1048,
    "end": 1049
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1050,
    "end": 1051
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1051,
    "end": 1052
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1053,
    "end": 1059
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1060,
    "end": 1061
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1061,
    "end": 1062
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1062,
    "end": 1063
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 1064,
    "end": 1067
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1067,
    "end": 1068
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1069,
    "end": 1076
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1076,
    "end": 1077
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1077,
    "end": 1078
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1079,
    "end": 1084
  },
  {
    "type": "Identifier",
    "value": "k",
    "start": 1085,
    "end": 1086
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1086,
    "end": 1087
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 1088,
    "end": 1093
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1094,
    "end": 1095
  },
  {
    "type": "Identifier",
    "value": "sNested",
    "start": 1096,
    "end": 1103
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1103,
    "end": 1104
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1106,
    "end": 1113
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1114,
    "end": 1119
  },
  {
    "type": "Identifier",
    "value": "sErr",
    "start": 1120,
    "end": 1124
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1124,
    "end": 1125
  },
  {
    "type": "Identifier",
    "value": "SetAt",
    "start": 1126,
    "end": 1131
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1131,
    "end": 1132
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 1132,
    "end": 1133
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1133,
    "end": 1139
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1139,
    "end": 1140
  },
  {
    "type": "Identifier",
    "value": "Array",
    "start": 1141,
    "end": 1146
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 1146,
    "end": 1147
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1147,
    "end": 1148
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 1149,
    "end": 1152
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1152,
    "end": 1153
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1154,
    "end": 1161
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1161,
    "end": 1162
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1162,
    "end": 1163
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1164,
    "end": 1169
  },
  {
    "type": "Identifier",
    "value": "l",
    "start": 1170,
    "end": 1171
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1171,
    "end": 1172
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 1173,
    "end": 1178
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1179,
    "end": 1180
  },
  {
    "type": "Identifier",
    "value": "sErr",
    "start": 1181,
    "end": 1185
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1185,
    "end": 1186
  }
]
```
