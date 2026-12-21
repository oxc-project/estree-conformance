__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "A",
        "optional": false,
        "typeAnnotation": null,
        "start": 67,
        "end": 68
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Ok",
              "optional": false,
              "typeAnnotation": null,
              "start": 85,
              "end": 87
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
                    "start": 88,
                    "end": 89
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 88,
                  "end": 89
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "E",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 91,
                    "end": 92
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 91,
                  "end": 92
                }
              ],
              "start": 87,
              "end": 93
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
                    "name": "value",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 96,
                    "end": 101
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
                        "start": 103,
                        "end": 104
                      },
                      "typeArguments": null,
                      "start": 103,
                      "end": 104
                    },
                    "start": 101,
                    "end": 104
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 96,
                  "end": 105
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "err",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 106,
                    "end": 109
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 113,
                        "end": 116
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
                              "start": 117,
                              "end": 118
                            },
                            "typeArguments": null,
                            "start": 117,
                            "end": 118
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "E",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 120,
                              "end": 121
                            },
                            "typeArguments": null,
                            "start": 120,
                            "end": 121
                          }
                        ],
                        "start": 116,
                        "end": 122
                      },
                      "start": 113,
                      "end": 122
                    },
                    "start": 111,
                    "end": 122
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 106,
                  "end": 122
                }
              ],
              "start": 94,
              "end": 124
            },
            "declare": false,
            "start": 75,
            "end": 124
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Err",
              "optional": false,
              "typeAnnotation": null,
              "start": 139,
              "end": 142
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
                    "start": 143,
                    "end": 144
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 143,
                  "end": 144
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "E",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 146,
                    "end": 147
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 146,
                  "end": 147
                }
              ],
              "start": 142,
              "end": 148
            },
            "extends": [],
            "body": {
              "type": "TSInterfaceBody",
              "body": [
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "orNull",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 151,
                    "end": 157
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 161,
                        "end": 164
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "T",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 165,
                                  "end": 166
                                },
                                "typeArguments": null,
                                "start": 165,
                                "end": 166
                              },
                              {
                                "type": "TSNullKeyword",
                                "start": 169,
                                "end": 173
                              }
                            ],
                            "start": 165,
                            "end": 173
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "E",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 175,
                              "end": 176
                            },
                            "typeArguments": null,
                            "start": 175,
                            "end": 176
                          }
                        ],
                        "start": 164,
                        "end": 177
                      },
                      "start": 161,
                      "end": 177
                    },
                    "start": 159,
                    "end": 177
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 151,
                  "end": 178
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ok",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 179,
                    "end": 181
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Ok",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 185,
                        "end": 187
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
                              "start": 188,
                              "end": 189
                            },
                            "typeArguments": null,
                            "start": 188,
                            "end": 189
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "E",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 191,
                              "end": 192
                            },
                            "typeArguments": null,
                            "start": 191,
                            "end": 192
                          }
                        ],
                        "start": 187,
                        "end": 193
                      },
                      "start": 185,
                      "end": 193
                    },
                    "start": 183,
                    "end": 193
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 179,
                  "end": 194
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "error",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 195,
                    "end": 200
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "E",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 202,
                        "end": 203
                      },
                      "typeArguments": null,
                      "start": 202,
                      "end": 203
                    },
                    "start": 200,
                    "end": 203
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 195,
                  "end": 203
                }
              ],
              "start": 149,
              "end": 205
            },
            "declare": false,
            "start": 129,
            "end": 205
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
                  "name": "ok",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Ok",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 229,
                        "end": 231
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 232,
                            "end": 238
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 240,
                                "end": 246
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 249,
                                "end": 255
                              }
                            ],
                            "start": 240,
                            "end": 255
                          }
                        ],
                        "start": 231,
                        "end": 256
                      },
                      "start": 229,
                      "end": 256
                    },
                    "start": 227,
                    "end": 256
                  },
                  "start": 225,
                  "end": 256
                },
                "init": null,
                "definite": false,
                "start": 225,
                "end": 256
              }
            ],
            "declare": true,
            "start": 211,
            "end": 256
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
                  "name": "err",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 280,
                        "end": 283
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 284,
                            "end": 290
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 292,
                            "end": 298
                          }
                        ],
                        "start": 283,
                        "end": 299
                      },
                      "start": 280,
                      "end": 299
                    },
                    "start": 278,
                    "end": 299
                  },
                  "start": 275,
                  "end": 299
                },
                "init": null,
                "definite": false,
                "start": 275,
                "end": 299
              }
            ],
            "declare": true,
            "start": 261,
            "end": 299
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
                    "name": "wider",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Err",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 325,
                          "end": 328
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 329,
                              "end": 335
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 337,
                                  "end": 343
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 346,
                                  "end": 353
                                }
                              ],
                              "start": 337,
                              "end": 353
                            }
                          ],
                          "start": 328,
                          "end": 354
                        },
                        "start": 325,
                        "end": 354
                      },
                      "start": 323,
                      "end": 354
                    },
                    "start": 318,
                    "end": 354
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "err",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 357,
                    "end": 360
                  },
                  "definite": false,
                  "start": 318,
                  "end": 360
                }
              ],
              "declare": false,
              "start": 312,
              "end": 360
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 305,
            "end": 360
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
                    "name": "bad",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Ok",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 383,
                          "end": 385
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 386,
                              "end": 392
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 394,
                                  "end": 400
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 403,
                                  "end": 410
                                }
                              ],
                              "start": 394,
                              "end": 410
                            }
                          ],
                          "start": 385,
                          "end": 411
                        },
                        "start": 383,
                        "end": 411
                      },
                      "start": 381,
                      "end": 411
                    },
                    "start": 378,
                    "end": 411
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ok",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 414,
                    "end": 416
                  },
                  "definite": false,
                  "start": 378,
                  "end": 416
                }
              ],
              "declare": false,
              "start": 372,
              "end": 416
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 365,
            "end": 416
          }
        ],
        "start": 69,
        "end": 427
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 57,
      "end": 427
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "B",
        "optional": false,
        "typeAnnotation": null,
        "start": 439,
        "end": 440
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Ok",
              "optional": false,
              "typeAnnotation": null,
              "start": 457,
              "end": 459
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
                    "start": 460,
                    "end": 461
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 460,
                  "end": 461
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "E",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 463,
                    "end": 464
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 463,
                  "end": 464
                }
              ],
              "start": 459,
              "end": 465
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
                    "name": "value",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 468,
                    "end": 473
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
                        "start": 475,
                        "end": 476
                      },
                      "typeArguments": null,
                      "start": 475,
                      "end": 476
                    },
                    "start": 473,
                    "end": 476
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 468,
                  "end": 477
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "err",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 478,
                    "end": 481
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 485,
                        "end": 488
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
                              "start": 489,
                              "end": 490
                            },
                            "typeArguments": null,
                            "start": 489,
                            "end": 490
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "E",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 492,
                              "end": 493
                            },
                            "typeArguments": null,
                            "start": 492,
                            "end": 493
                          }
                        ],
                        "start": 488,
                        "end": 494
                      },
                      "start": 485,
                      "end": 494
                    },
                    "start": 483,
                    "end": 494
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 478,
                  "end": 494
                }
              ],
              "start": 466,
              "end": 496
            },
            "declare": false,
            "start": 447,
            "end": 496
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Err",
              "optional": false,
              "typeAnnotation": null,
              "start": 511,
              "end": 514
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
                    "start": 515,
                    "end": 516
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 515,
                  "end": 516
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "E",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 518,
                    "end": 519
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 518,
                  "end": 519
                }
              ],
              "start": 514,
              "end": 520
            },
            "extends": [],
            "body": {
              "type": "TSInterfaceBody",
              "body": [
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "orNull",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 523,
                    "end": 529
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 533,
                        "end": 536
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "T",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 537,
                                  "end": 538
                                },
                                "typeArguments": null,
                                "start": 537,
                                "end": 538
                              },
                              {
                                "type": "TSNullKeyword",
                                "start": 541,
                                "end": 545
                              }
                            ],
                            "start": 537,
                            "end": 545
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "E",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 547,
                              "end": 548
                            },
                            "typeArguments": null,
                            "start": 547,
                            "end": 548
                          }
                        ],
                        "start": 536,
                        "end": 549
                      },
                      "start": 533,
                      "end": 549
                    },
                    "start": 531,
                    "end": 549
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 523,
                  "end": 550
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ok",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 551,
                    "end": 553
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Ok",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 557,
                        "end": 559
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
                              "start": 560,
                              "end": 561
                            },
                            "typeArguments": null,
                            "start": 560,
                            "end": 561
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "E",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 563,
                              "end": 564
                            },
                            "typeArguments": null,
                            "start": 563,
                            "end": 564
                          }
                        ],
                        "start": 559,
                        "end": 565
                      },
                      "start": 557,
                      "end": 565
                    },
                    "start": 555,
                    "end": 565
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 551,
                  "end": 566
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "error",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 567,
                    "end": 572
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "E",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 574,
                        "end": 575
                      },
                      "typeArguments": null,
                      "start": 574,
                      "end": 575
                    },
                    "start": 572,
                    "end": 575
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 567,
                  "end": 575
                }
              ],
              "start": 521,
              "end": 577
            },
            "declare": false,
            "start": 501,
            "end": 577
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
                  "name": "ok",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Ok",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 601,
                        "end": 603
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 604,
                            "end": 610
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 612,
                                "end": 618
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 621,
                                "end": 627
                              }
                            ],
                            "start": 612,
                            "end": 627
                          }
                        ],
                        "start": 603,
                        "end": 628
                      },
                      "start": 601,
                      "end": 628
                    },
                    "start": 599,
                    "end": 628
                  },
                  "start": 597,
                  "end": 628
                },
                "init": null,
                "definite": false,
                "start": 597,
                "end": 628
              }
            ],
            "declare": true,
            "start": 583,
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
                  "name": "err",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 652,
                        "end": 655
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 656,
                            "end": 662
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 664,
                            "end": 670
                          }
                        ],
                        "start": 655,
                        "end": 671
                      },
                      "start": 652,
                      "end": 671
                    },
                    "start": 650,
                    "end": 671
                  },
                  "start": 647,
                  "end": 671
                },
                "init": null,
                "definite": false,
                "start": 647,
                "end": 671
              }
            ],
            "declare": true,
            "start": 633,
            "end": 671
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
                    "name": "bad",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Ok",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 758,
                          "end": 760
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 761,
                              "end": 767
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 769,
                                  "end": 775
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 778,
                                  "end": 785
                                }
                              ],
                              "start": 769,
                              "end": 785
                            }
                          ],
                          "start": 760,
                          "end": 786
                        },
                        "start": 758,
                        "end": 786
                      },
                      "start": 756,
                      "end": 786
                    },
                    "start": 753,
                    "end": 786
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ok",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 789,
                    "end": 791
                  },
                  "definite": false,
                  "start": 753,
                  "end": 791
                }
              ],
              "declare": false,
              "start": 747,
              "end": 791
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 740,
            "end": 791
          }
        ],
        "start": 441,
        "end": 802
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 429,
      "end": 802
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "C",
        "optional": false,
        "typeAnnotation": null,
        "start": 814,
        "end": 815
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "ExportNamedDeclaration",
            "declaration": {
              "type": "TSInterfaceDeclaration",
              "id": {
                "type": "Identifier",
                "decorators": [],
                "name": "Err",
                "optional": false,
                "typeAnnotation": null,
                "start": 839,
                "end": 842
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
                      "start": 843,
                      "end": 844
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 843,
                    "end": 844
                  },
                  {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 846,
                      "end": 847
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 846,
                    "end": 847
                  }
                ],
                "start": 842,
                "end": 848
              },
              "extends": [],
              "body": {
                "type": "TSInterfaceBody",
                "body": [
                  {
                    "type": "TSMethodSignature",
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "orNull",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 851,
                      "end": 857
                    },
                    "computed": false,
                    "optional": false,
                    "kind": "method",
                    "typeParameters": null,
                    "params": [],
                    "returnType": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Err",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 861,
                          "end": 864
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSTypeReference",
                                  "typeName": {
                                    "type": "Identifier",
                                    "decorators": [],
                                    "name": "T",
                                    "optional": false,
                                    "typeAnnotation": null,
                                    "start": 865,
                                    "end": 866
                                  },
                                  "typeArguments": null,
                                  "start": 865,
                                  "end": 866
                                },
                                {
                                  "type": "TSNullKeyword",
                                  "start": 869,
                                  "end": 873
                                }
                              ],
                              "start": 865,
                              "end": 873
                            },
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "E",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 875,
                                "end": 876
                              },
                              "typeArguments": null,
                              "start": 875,
                              "end": 876
                            }
                          ],
                          "start": 864,
                          "end": 877
                        },
                        "start": 861,
                        "end": 877
                      },
                      "start": 859,
                      "end": 877
                    },
                    "accessibility": null,
                    "readonly": false,
                    "static": false,
                    "start": 851,
                    "end": 878
                  },
                  {
                    "type": "TSMethodSignature",
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "ok",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 879,
                      "end": 881
                    },
                    "computed": false,
                    "optional": false,
                    "kind": "method",
                    "typeParameters": null,
                    "params": [],
                    "returnType": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Ok",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 885,
                          "end": 887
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
                                "start": 888,
                                "end": 889
                              },
                              "typeArguments": null,
                              "start": 888,
                              "end": 889
                            },
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "E",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 891,
                                "end": 892
                              },
                              "typeArguments": null,
                              "start": 891,
                              "end": 892
                            }
                          ],
                          "start": 887,
                          "end": 893
                        },
                        "start": 885,
                        "end": 893
                      },
                      "start": 883,
                      "end": 893
                    },
                    "accessibility": null,
                    "readonly": false,
                    "static": false,
                    "start": 879,
                    "end": 894
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "error",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 895,
                      "end": 900
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "E",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 902,
                          "end": 903
                        },
                        "typeArguments": null,
                        "start": 902,
                        "end": 903
                      },
                      "start": 900,
                      "end": 903
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 895,
                    "end": 903
                  }
                ],
                "start": 849,
                "end": 905
              },
              "declare": false,
              "start": 829,
              "end": 905
            },
            "specifiers": [],
            "source": null,
            "exportKind": "type",
            "attributes": [],
            "start": 822,
            "end": 905
          },
          {
            "type": "ExportNamedDeclaration",
            "declaration": {
              "type": "TSInterfaceDeclaration",
              "id": {
                "type": "Identifier",
                "decorators": [],
                "name": "Ok",
                "optional": false,
                "typeAnnotation": null,
                "start": 927,
                "end": 929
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
                      "start": 930,
                      "end": 931
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 930,
                    "end": 931
                  },
                  {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 933,
                      "end": 934
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 933,
                    "end": 934
                  }
                ],
                "start": 929,
                "end": 935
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
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 938,
                      "end": 943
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
                          "start": 945,
                          "end": 946
                        },
                        "typeArguments": null,
                        "start": 945,
                        "end": 946
                      },
                      "start": 943,
                      "end": 946
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 938,
                    "end": 947
                  },
                  {
                    "type": "TSMethodSignature",
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "err",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 948,
                      "end": 951
                    },
                    "computed": false,
                    "optional": false,
                    "kind": "method",
                    "typeParameters": null,
                    "params": [],
                    "returnType": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Err",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 955,
                          "end": 958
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
                                "start": 959,
                                "end": 960
                              },
                              "typeArguments": null,
                              "start": 959,
                              "end": 960
                            },
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "E",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 962,
                                "end": 963
                              },
                              "typeArguments": null,
                              "start": 962,
                              "end": 963
                            }
                          ],
                          "start": 958,
                          "end": 964
                        },
                        "start": 955,
                        "end": 964
                      },
                      "start": 953,
                      "end": 964
                    },
                    "accessibility": null,
                    "readonly": false,
                    "static": false,
                    "start": 948,
                    "end": 964
                  }
                ],
                "start": 936,
                "end": 966
              },
              "declare": false,
              "start": 917,
              "end": 966
            },
            "specifiers": [],
            "source": null,
            "exportKind": "type",
            "attributes": [],
            "start": 910,
            "end": 966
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
                  "name": "ok",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Ok",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 989,
                        "end": 991
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 992,
                            "end": 998
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 1000,
                                "end": 1006
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 1009,
                                "end": 1015
                              }
                            ],
                            "start": 1000,
                            "end": 1015
                          }
                        ],
                        "start": 991,
                        "end": 1016
                      },
                      "start": 989,
                      "end": 1016
                    },
                    "start": 987,
                    "end": 1016
                  },
                  "start": 985,
                  "end": 1016
                },
                "init": null,
                "definite": false,
                "start": 985,
                "end": 1016
              }
            ],
            "declare": true,
            "start": 971,
            "end": 1016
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
                    "name": "bad",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Ok",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1039,
                          "end": 1041
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 1042,
                              "end": 1048
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 1050,
                                  "end": 1056
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 1059,
                                  "end": 1066
                                }
                              ],
                              "start": 1050,
                              "end": 1066
                            }
                          ],
                          "start": 1041,
                          "end": 1067
                        },
                        "start": 1039,
                        "end": 1067
                      },
                      "start": 1037,
                      "end": 1067
                    },
                    "start": 1034,
                    "end": 1067
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ok",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1070,
                    "end": 1072
                  },
                  "definite": false,
                  "start": 1034,
                  "end": 1072
                }
              ],
              "declare": false,
              "start": 1028,
              "end": 1072
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1021,
            "end": 1072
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
                  "name": "err",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1096,
                        "end": 1099
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 1100,
                            "end": 1106
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 1108,
                            "end": 1114
                          }
                        ],
                        "start": 1099,
                        "end": 1115
                      },
                      "start": 1096,
                      "end": 1115
                    },
                    "start": 1094,
                    "end": 1115
                  },
                  "start": 1091,
                  "end": 1115
                },
                "init": null,
                "definite": false,
                "start": 1091,
                "end": 1115
              }
            ],
            "declare": true,
            "start": 1077,
            "end": 1115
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
                    "name": "wider",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Err",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1140,
                          "end": 1143
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 1144,
                              "end": 1150
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 1152,
                                  "end": 1158
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 1161,
                                  "end": 1168
                                }
                              ],
                              "start": 1152,
                              "end": 1168
                            }
                          ],
                          "start": 1143,
                          "end": 1169
                        },
                        "start": 1140,
                        "end": 1169
                      },
                      "start": 1138,
                      "end": 1169
                    },
                    "start": 1133,
                    "end": 1169
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "err",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1172,
                    "end": 1175
                  },
                  "definite": false,
                  "start": 1133,
                  "end": 1175
                }
              ],
              "declare": false,
              "start": 1127,
              "end": 1175
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1120,
            "end": 1175
          }
        ],
        "start": 816,
        "end": 1177
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 804,
      "end": 1177
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "D",
        "optional": false,
        "typeAnnotation": null,
        "start": 1189,
        "end": 1190
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "ExportNamedDeclaration",
            "declaration": {
              "type": "TSInterfaceDeclaration",
              "id": {
                "type": "Identifier",
                "decorators": [],
                "name": "Err",
                "optional": false,
                "typeAnnotation": null,
                "start": 1214,
                "end": 1217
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
                      "start": 1218,
                      "end": 1219
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 1218,
                    "end": 1219
                  },
                  {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1221,
                      "end": 1222
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 1221,
                    "end": 1222
                  }
                ],
                "start": 1217,
                "end": 1223
              },
              "extends": [],
              "body": {
                "type": "TSInterfaceBody",
                "body": [
                  {
                    "type": "TSMethodSignature",
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "orNull",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1226,
                      "end": 1232
                    },
                    "computed": false,
                    "optional": false,
                    "kind": "method",
                    "typeParameters": null,
                    "params": [],
                    "returnType": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Err",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1236,
                          "end": 1239
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSTypeReference",
                                  "typeName": {
                                    "type": "Identifier",
                                    "decorators": [],
                                    "name": "T",
                                    "optional": false,
                                    "typeAnnotation": null,
                                    "start": 1240,
                                    "end": 1241
                                  },
                                  "typeArguments": null,
                                  "start": 1240,
                                  "end": 1241
                                },
                                {
                                  "type": "TSNullKeyword",
                                  "start": 1244,
                                  "end": 1248
                                }
                              ],
                              "start": 1240,
                              "end": 1248
                            },
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "E",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 1250,
                                "end": 1251
                              },
                              "typeArguments": null,
                              "start": 1250,
                              "end": 1251
                            }
                          ],
                          "start": 1239,
                          "end": 1252
                        },
                        "start": 1236,
                        "end": 1252
                      },
                      "start": 1234,
                      "end": 1252
                    },
                    "accessibility": null,
                    "readonly": false,
                    "static": false,
                    "start": 1226,
                    "end": 1253
                  },
                  {
                    "type": "TSMethodSignature",
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "ok",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1254,
                      "end": 1256
                    },
                    "computed": false,
                    "optional": false,
                    "kind": "method",
                    "typeParameters": null,
                    "params": [],
                    "returnType": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Ok",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1260,
                          "end": 1262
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
                                "start": 1263,
                                "end": 1264
                              },
                              "typeArguments": null,
                              "start": 1263,
                              "end": 1264
                            },
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "E",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 1266,
                                "end": 1267
                              },
                              "typeArguments": null,
                              "start": 1266,
                              "end": 1267
                            }
                          ],
                          "start": 1262,
                          "end": 1268
                        },
                        "start": 1260,
                        "end": 1268
                      },
                      "start": 1258,
                      "end": 1268
                    },
                    "accessibility": null,
                    "readonly": false,
                    "static": false,
                    "start": 1254,
                    "end": 1269
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": false,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "error",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1270,
                      "end": 1275
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "E",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1277,
                          "end": 1278
                        },
                        "typeArguments": null,
                        "start": 1277,
                        "end": 1278
                      },
                      "start": 1275,
                      "end": 1278
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1270,
                    "end": 1278
                  }
                ],
                "start": 1224,
                "end": 1280
              },
              "declare": false,
              "start": 1204,
              "end": 1280
            },
            "specifiers": [],
            "source": null,
            "exportKind": "type",
            "attributes": [],
            "start": 1197,
            "end": 1280
          },
          {
            "type": "ExportNamedDeclaration",
            "declaration": {
              "type": "TSInterfaceDeclaration",
              "id": {
                "type": "Identifier",
                "decorators": [],
                "name": "Ok",
                "optional": false,
                "typeAnnotation": null,
                "start": 1302,
                "end": 1304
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
                      "start": 1305,
                      "end": 1306
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 1305,
                    "end": 1306
                  },
                  {
                    "type": "TSTypeParameter",
                    "name": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "E",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1308,
                      "end": 1309
                    },
                    "constraint": null,
                    "default": null,
                    "in": false,
                    "out": false,
                    "const": false,
                    "start": 1308,
                    "end": 1309
                  }
                ],
                "start": 1304,
                "end": 1310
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
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1313,
                      "end": 1318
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
                          "start": 1320,
                          "end": 1321
                        },
                        "typeArguments": null,
                        "start": 1320,
                        "end": 1321
                      },
                      "start": 1318,
                      "end": 1321
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1313,
                    "end": 1322
                  },
                  {
                    "type": "TSMethodSignature",
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "err",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1323,
                      "end": 1326
                    },
                    "computed": false,
                    "optional": false,
                    "kind": "method",
                    "typeParameters": null,
                    "params": [],
                    "returnType": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Err",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1330,
                          "end": 1333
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
                                "start": 1334,
                                "end": 1335
                              },
                              "typeArguments": null,
                              "start": 1334,
                              "end": 1335
                            },
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "E",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 1337,
                                "end": 1338
                              },
                              "typeArguments": null,
                              "start": 1337,
                              "end": 1338
                            }
                          ],
                          "start": 1333,
                          "end": 1339
                        },
                        "start": 1330,
                        "end": 1339
                      },
                      "start": 1328,
                      "end": 1339
                    },
                    "accessibility": null,
                    "readonly": false,
                    "static": false,
                    "start": 1323,
                    "end": 1339
                  }
                ],
                "start": 1311,
                "end": 1341
              },
              "declare": false,
              "start": 1292,
              "end": 1341
            },
            "specifiers": [],
            "source": null,
            "exportKind": "type",
            "attributes": [],
            "start": 1285,
            "end": 1341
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
                  "name": "err",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Err",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1365,
                        "end": 1368
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 1369,
                            "end": 1375
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 1377,
                            "end": 1383
                          }
                        ],
                        "start": 1368,
                        "end": 1384
                      },
                      "start": 1365,
                      "end": 1384
                    },
                    "start": 1363,
                    "end": 1384
                  },
                  "start": 1360,
                  "end": 1384
                },
                "init": null,
                "definite": false,
                "start": 1360,
                "end": 1384
              }
            ],
            "declare": true,
            "start": 1346,
            "end": 1384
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
                    "name": "wider",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Err",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1409,
                          "end": 1412
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 1413,
                              "end": 1419
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 1421,
                                  "end": 1427
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 1430,
                                  "end": 1437
                                }
                              ],
                              "start": 1421,
                              "end": 1437
                            }
                          ],
                          "start": 1412,
                          "end": 1438
                        },
                        "start": 1409,
                        "end": 1438
                      },
                      "start": 1407,
                      "end": 1438
                    },
                    "start": 1402,
                    "end": 1438
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "err",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1441,
                    "end": 1444
                  },
                  "definite": false,
                  "start": 1402,
                  "end": 1444
                }
              ],
              "declare": false,
              "start": 1396,
              "end": 1444
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1389,
            "end": 1444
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
                  "name": "ok",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Ok",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1467,
                        "end": 1469
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 1470,
                            "end": 1476
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 1478,
                                "end": 1484
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 1487,
                                "end": 1493
                              }
                            ],
                            "start": 1478,
                            "end": 1493
                          }
                        ],
                        "start": 1469,
                        "end": 1494
                      },
                      "start": 1467,
                      "end": 1494
                    },
                    "start": 1465,
                    "end": 1494
                  },
                  "start": 1463,
                  "end": 1494
                },
                "init": null,
                "definite": false,
                "start": 1463,
                "end": 1494
              }
            ],
            "declare": true,
            "start": 1449,
            "end": 1494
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
                    "name": "bad",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Ok",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1517,
                          "end": 1519
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 1520,
                              "end": 1526
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 1528,
                                  "end": 1534
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 1537,
                                  "end": 1544
                                }
                              ],
                              "start": 1528,
                              "end": 1544
                            }
                          ],
                          "start": 1519,
                          "end": 1545
                        },
                        "start": 1517,
                        "end": 1545
                      },
                      "start": 1515,
                      "end": 1545
                    },
                    "start": 1512,
                    "end": 1545
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ok",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1548,
                    "end": 1550
                  },
                  "definite": false,
                  "start": 1512,
                  "end": 1550
                }
              ],
              "declare": false,
              "start": 1506,
              "end": 1550
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1499,
            "end": 1550
          }
        ],
        "start": 1191,
        "end": 1552
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 1179,
      "end": 1552
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 1552
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 57,
    "end": 66
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 67,
    "end": 68
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 69,
    "end": 70
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 75,
    "end": 84
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 85,
    "end": 87
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 87,
    "end": 88
  },
  {
    "type": "Identifier",
    "value": "T",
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
    "type": "Identifier",
    "value": "E",
    "start": 91,
    "end": 92
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 92,
    "end": 93
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 94,
    "end": 95
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 96,
    "end": 101
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 101,
    "end": 102
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 103,
    "end": 104
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 104,
    "end": 105
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 106,
    "end": 109
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 109,
    "end": 110
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 110,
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
    "value": "Err",
    "start": 113,
    "end": 116
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 116,
    "end": 117
  },
  {
    "type": "Identifier",
    "value": "T",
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
    "value": "E",
    "start": 120,
    "end": 121
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 121,
    "end": 122
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 123,
    "end": 124
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 129,
    "end": 138
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 139,
    "end": 142
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 142,
    "end": 143
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 143,
    "end": 144
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 144,
    "end": 145
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 146,
    "end": 147
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 147,
    "end": 148
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 149,
    "end": 150
  },
  {
    "type": "Identifier",
    "value": "orNull",
    "start": 151,
    "end": 157
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 157,
    "end": 158
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 158,
    "end": 159
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 159,
    "end": 160
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 161,
    "end": 164
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 164,
    "end": 165
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 165,
    "end": 166
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 167,
    "end": 168
  },
  {
    "type": "Null",
    "value": "null",
    "start": 169,
    "end": 173
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 173,
    "end": 174
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 175,
    "end": 176
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 176,
    "end": 177
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 177,
    "end": 178
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 179,
    "end": 181
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 181,
    "end": 182
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 182,
    "end": 183
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 183,
    "end": 184
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 185,
    "end": 187
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 187,
    "end": 188
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 188,
    "end": 189
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 189,
    "end": 190
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 191,
    "end": 192
  },
  {
    "type": "Punctuator",
    "value": ">",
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
    "type": "Identifier",
    "value": "error",
    "start": 195,
    "end": 200
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 200,
    "end": 201
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 202,
    "end": 203
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 204,
    "end": 205
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 211,
    "end": 218
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 219,
    "end": 224
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 225,
    "end": 227
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 227,
    "end": 228
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 229,
    "end": 231
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 231,
    "end": 232
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 232,
    "end": 238
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 238,
    "end": 239
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 240,
    "end": 246
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 247,
    "end": 248
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 249,
    "end": 255
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 255,
    "end": 256
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 261,
    "end": 268
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 269,
    "end": 274
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 275,
    "end": 278
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 278,
    "end": 279
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 280,
    "end": 283
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 283,
    "end": 284
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 284,
    "end": 290
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 290,
    "end": 291
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 292,
    "end": 298
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 298,
    "end": 299
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 305,
    "end": 311
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 312,
    "end": 317
  },
  {
    "type": "Identifier",
    "value": "wider",
    "start": 318,
    "end": 323
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 323,
    "end": 324
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 325,
    "end": 328
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 328,
    "end": 329
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 329,
    "end": 335
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 335,
    "end": 336
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 337,
    "end": 343
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 344,
    "end": 345
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 346,
    "end": 353
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 353,
    "end": 354
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 355,
    "end": 356
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 357,
    "end": 360
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 365,
    "end": 371
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 372,
    "end": 377
  },
  {
    "type": "Identifier",
    "value": "bad",
    "start": 378,
    "end": 381
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 381,
    "end": 382
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 383,
    "end": 385
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 385,
    "end": 386
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 386,
    "end": 392
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 392,
    "end": 393
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 394,
    "end": 400
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 401,
    "end": 402
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 403,
    "end": 410
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 410,
    "end": 411
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 412,
    "end": 413
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 414,
    "end": 416
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 426,
    "end": 427
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 429,
    "end": 438
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 439,
    "end": 440
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 441,
    "end": 442
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 447,
    "end": 456
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 457,
    "end": 459
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 459,
    "end": 460
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 460,
    "end": 461
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 461,
    "end": 462
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 463,
    "end": 464
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 464,
    "end": 465
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 466,
    "end": 467
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 468,
    "end": 473
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 473,
    "end": 474
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 475,
    "end": 476
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 476,
    "end": 477
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 478,
    "end": 481
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 481,
    "end": 482
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 482,
    "end": 483
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 483,
    "end": 484
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 485,
    "end": 488
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 488,
    "end": 489
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 489,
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
    "value": "E",
    "start": 492,
    "end": 493
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 493,
    "end": 494
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 495,
    "end": 496
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 501,
    "end": 510
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 511,
    "end": 514
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 514,
    "end": 515
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 515,
    "end": 516
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 516,
    "end": 517
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 518,
    "end": 519
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 519,
    "end": 520
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 521,
    "end": 522
  },
  {
    "type": "Identifier",
    "value": "orNull",
    "start": 523,
    "end": 529
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 529,
    "end": 530
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 530,
    "end": 531
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 531,
    "end": 532
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 533,
    "end": 536
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 536,
    "end": 537
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 537,
    "end": 538
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 539,
    "end": 540
  },
  {
    "type": "Null",
    "value": "null",
    "start": 541,
    "end": 545
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 545,
    "end": 546
  },
  {
    "type": "Identifier",
    "value": "E",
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
    "value": "ok",
    "start": 551,
    "end": 553
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 553,
    "end": 554
  },
  {
    "type": "Punctuator",
    "value": ")",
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
    "value": "Ok",
    "start": 557,
    "end": 559
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 559,
    "end": 560
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 560,
    "end": 561
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 561,
    "end": 562
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 563,
    "end": 564
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 564,
    "end": 565
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 565,
    "end": 566
  },
  {
    "type": "Identifier",
    "value": "error",
    "start": 567,
    "end": 572
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 572,
    "end": 573
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 574,
    "end": 575
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 576,
    "end": 577
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 583,
    "end": 590
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 591,
    "end": 596
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 597,
    "end": 599
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 599,
    "end": 600
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 601,
    "end": 603
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 603,
    "end": 604
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 604,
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
    "value": "string",
    "start": 612,
    "end": 618
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 619,
    "end": 620
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 621,
    "end": 627
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 627,
    "end": 628
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 633,
    "end": 640
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 641,
    "end": 646
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 647,
    "end": 650
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 650,
    "end": 651
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 652,
    "end": 655
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 655,
    "end": 656
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 656,
    "end": 662
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 662,
    "end": 663
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 664,
    "end": 670
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 670,
    "end": 671
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 740,
    "end": 746
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 747,
    "end": 752
  },
  {
    "type": "Identifier",
    "value": "bad",
    "start": 753,
    "end": 756
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 756,
    "end": 757
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 758,
    "end": 760
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 760,
    "end": 761
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 761,
    "end": 767
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 767,
    "end": 768
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 769,
    "end": 775
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 776,
    "end": 777
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 778,
    "end": 785
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 785,
    "end": 786
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 787,
    "end": 788
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 789,
    "end": 791
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 801,
    "end": 802
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 804,
    "end": 813
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 814,
    "end": 815
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 816,
    "end": 817
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 822,
    "end": 828
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 829,
    "end": 838
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 839,
    "end": 842
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 842,
    "end": 843
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 843,
    "end": 844
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 844,
    "end": 845
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 846,
    "end": 847
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 847,
    "end": 848
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 849,
    "end": 850
  },
  {
    "type": "Identifier",
    "value": "orNull",
    "start": 851,
    "end": 857
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 857,
    "end": 858
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 858,
    "end": 859
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 859,
    "end": 860
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 861,
    "end": 864
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 864,
    "end": 865
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 865,
    "end": 866
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 867,
    "end": 868
  },
  {
    "type": "Null",
    "value": "null",
    "start": 869,
    "end": 873
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 873,
    "end": 874
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 875,
    "end": 876
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 876,
    "end": 877
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 877,
    "end": 878
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 879,
    "end": 881
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 881,
    "end": 882
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 882,
    "end": 883
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 883,
    "end": 884
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 885,
    "end": 887
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 887,
    "end": 888
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 888,
    "end": 889
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 889,
    "end": 890
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 891,
    "end": 892
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 892,
    "end": 893
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 893,
    "end": 894
  },
  {
    "type": "Identifier",
    "value": "error",
    "start": 895,
    "end": 900
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 900,
    "end": 901
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 902,
    "end": 903
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 904,
    "end": 905
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 910,
    "end": 916
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 917,
    "end": 926
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 927,
    "end": 929
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 929,
    "end": 930
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 930,
    "end": 931
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 931,
    "end": 932
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 933,
    "end": 934
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 934,
    "end": 935
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 936,
    "end": 937
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 938,
    "end": 943
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 943,
    "end": 944
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 945,
    "end": 946
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 946,
    "end": 947
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 948,
    "end": 951
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 951,
    "end": 952
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 952,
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
    "value": "Err",
    "start": 955,
    "end": 958
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 958,
    "end": 959
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 959,
    "end": 960
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 960,
    "end": 961
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 962,
    "end": 963
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 963,
    "end": 964
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 965,
    "end": 966
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 971,
    "end": 978
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 979,
    "end": 984
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 985,
    "end": 987
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 987,
    "end": 988
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 989,
    "end": 991
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 991,
    "end": 992
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 992,
    "end": 998
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 998,
    "end": 999
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1000,
    "end": 1006
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1007,
    "end": 1008
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1009,
    "end": 1015
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1015,
    "end": 1016
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1021,
    "end": 1027
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1028,
    "end": 1033
  },
  {
    "type": "Identifier",
    "value": "bad",
    "start": 1034,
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
    "value": "Ok",
    "start": 1039,
    "end": 1041
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1041,
    "end": 1042
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1042,
    "end": 1048
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1048,
    "end": 1049
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1050,
    "end": 1056
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1057,
    "end": 1058
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1059,
    "end": 1066
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1066,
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
    "value": "ok",
    "start": 1070,
    "end": 1072
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1077,
    "end": 1084
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1085,
    "end": 1090
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 1091,
    "end": 1094
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1094,
    "end": 1095
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 1096,
    "end": 1099
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1099,
    "end": 1100
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1100,
    "end": 1106
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1106,
    "end": 1107
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1108,
    "end": 1114
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1114,
    "end": 1115
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1120,
    "end": 1126
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1127,
    "end": 1132
  },
  {
    "type": "Identifier",
    "value": "wider",
    "start": 1133,
    "end": 1138
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1138,
    "end": 1139
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 1140,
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
    "value": "number",
    "start": 1144,
    "end": 1150
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1150,
    "end": 1151
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1152,
    "end": 1158
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1159,
    "end": 1160
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1161,
    "end": 1168
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1168,
    "end": 1169
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1170,
    "end": 1171
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 1172,
    "end": 1175
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1176,
    "end": 1177
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 1179,
    "end": 1188
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1189,
    "end": 1190
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1191,
    "end": 1192
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1197,
    "end": 1203
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1204,
    "end": 1213
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 1214,
    "end": 1217
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1217,
    "end": 1218
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1218,
    "end": 1219
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1219,
    "end": 1220
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1221,
    "end": 1222
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1222,
    "end": 1223
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1224,
    "end": 1225
  },
  {
    "type": "Identifier",
    "value": "orNull",
    "start": 1226,
    "end": 1232
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1232,
    "end": 1233
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1233,
    "end": 1234
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1234,
    "end": 1235
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 1236,
    "end": 1239
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1239,
    "end": 1240
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1240,
    "end": 1241
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1242,
    "end": 1243
  },
  {
    "type": "Null",
    "value": "null",
    "start": 1244,
    "end": 1248
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1248,
    "end": 1249
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1250,
    "end": 1251
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1251,
    "end": 1252
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1252,
    "end": 1253
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 1254,
    "end": 1256
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1256,
    "end": 1257
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1257,
    "end": 1258
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1258,
    "end": 1259
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 1260,
    "end": 1262
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1262,
    "end": 1263
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1263,
    "end": 1264
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1264,
    "end": 1265
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1266,
    "end": 1267
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1267,
    "end": 1268
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1268,
    "end": 1269
  },
  {
    "type": "Identifier",
    "value": "error",
    "start": 1270,
    "end": 1275
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1275,
    "end": 1276
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1277,
    "end": 1278
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1279,
    "end": 1280
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1285,
    "end": 1291
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1292,
    "end": 1301
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 1302,
    "end": 1304
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1304,
    "end": 1305
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1305,
    "end": 1306
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1306,
    "end": 1307
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1308,
    "end": 1309
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1309,
    "end": 1310
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1311,
    "end": 1312
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1313,
    "end": 1318
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1318,
    "end": 1319
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1320,
    "end": 1321
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1321,
    "end": 1322
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 1323,
    "end": 1326
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1326,
    "end": 1327
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1327,
    "end": 1328
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1328,
    "end": 1329
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 1330,
    "end": 1333
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1333,
    "end": 1334
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1334,
    "end": 1335
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1335,
    "end": 1336
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 1337,
    "end": 1338
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1338,
    "end": 1339
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1340,
    "end": 1341
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1346,
    "end": 1353
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1354,
    "end": 1359
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 1360,
    "end": 1363
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1363,
    "end": 1364
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 1365,
    "end": 1368
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1368,
    "end": 1369
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1369,
    "end": 1375
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1375,
    "end": 1376
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1377,
    "end": 1383
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1383,
    "end": 1384
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1389,
    "end": 1395
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1396,
    "end": 1401
  },
  {
    "type": "Identifier",
    "value": "wider",
    "start": 1402,
    "end": 1407
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1407,
    "end": 1408
  },
  {
    "type": "Identifier",
    "value": "Err",
    "start": 1409,
    "end": 1412
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1412,
    "end": 1413
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1413,
    "end": 1419
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1419,
    "end": 1420
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1421,
    "end": 1427
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1428,
    "end": 1429
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1430,
    "end": 1437
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1437,
    "end": 1438
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1439,
    "end": 1440
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 1441,
    "end": 1444
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1449,
    "end": 1456
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1457,
    "end": 1462
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 1463,
    "end": 1465
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1465,
    "end": 1466
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 1467,
    "end": 1469
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1469,
    "end": 1470
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1470,
    "end": 1476
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1476,
    "end": 1477
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1478,
    "end": 1484
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1485,
    "end": 1486
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1487,
    "end": 1493
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1493,
    "end": 1494
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1499,
    "end": 1505
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1506,
    "end": 1511
  },
  {
    "type": "Identifier",
    "value": "bad",
    "start": 1512,
    "end": 1515
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1515,
    "end": 1516
  },
  {
    "type": "Identifier",
    "value": "Ok",
    "start": 1517,
    "end": 1519
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1519,
    "end": 1520
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1520,
    "end": 1526
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1526,
    "end": 1527
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1528,
    "end": 1534
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1535,
    "end": 1536
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1537,
    "end": 1544
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1544,
    "end": 1545
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1546,
    "end": 1547
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 1548,
    "end": 1550
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1551,
    "end": 1552
  }
]
```
