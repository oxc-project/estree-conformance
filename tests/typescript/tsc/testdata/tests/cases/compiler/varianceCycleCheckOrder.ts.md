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
        "name": "CovariantProperty",
        "optional": false,
        "typeAnnotation": null,
        "start": 246,
        "end": 263
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 280,
              "end": 282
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
                    "start": 283,
                    "end": 284
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 283,
                  "end": 284
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 286,
                    "end": 287
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 286,
                  "end": 287
                }
              ],
              "start": 282,
              "end": 288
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 291,
                    "end": 295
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
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 299,
                        "end": 301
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
                              "start": 302,
                              "end": 303
                            },
                            "typeArguments": null,
                            "start": 302,
                            "end": 303
                          }
                        ],
                        "start": 301,
                        "end": 304
                      },
                      "start": 299,
                      "end": 304
                    },
                    "start": 297,
                    "end": 304
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 291,
                  "end": 305
                },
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
                    "start": 306,
                    "end": 311
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "U",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 313,
                        "end": 314
                      },
                      "typeArguments": null,
                      "start": 313,
                      "end": 314
                    },
                    "start": 311,
                    "end": 314
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 306,
                  "end": 315
                }
              ],
              "start": 289,
              "end": 317
            },
            "declare": false,
            "start": 270,
            "end": 317
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 332,
              "end": 334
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
                    "start": 335,
                    "end": 336
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 335,
                  "end": 336
                }
              ],
              "start": 334,
              "end": 337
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 340,
                    "end": 344
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 346,
                        "end": 348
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
                              "start": 349,
                              "end": 350
                            },
                            "typeArguments": null,
                            "start": 349,
                            "end": 350
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 352,
                              "end": 353
                            },
                            "typeArguments": null,
                            "start": 352,
                            "end": 353
                          }
                        ],
                        "start": 348,
                        "end": 354
                      },
                      "start": 346,
                      "end": 354
                    },
                    "start": 344,
                    "end": 354
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 340,
                  "end": 355
                }
              ],
              "start": 338,
              "end": 357
            },
            "declare": false,
            "start": 322,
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 381,
                        "end": 383
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 384,
                            "end": 390
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 392,
                            "end": 398
                          }
                        ],
                        "start": 383,
                        "end": 399
                      },
                      "start": 381,
                      "end": 399
                    },
                    "start": 379,
                    "end": 399
                  },
                  "start": 377,
                  "end": 399
                },
                "init": null,
                "definite": false,
                "start": 377,
                "end": 399
              }
            ],
            "declare": true,
            "start": 363,
            "end": 400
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 427,
                          "end": 429
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 430,
                              "end": 436
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 438,
                                  "end": 444
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 447,
                                  "end": 454
                                }
                              ],
                              "start": 438,
                              "end": 454
                            }
                          ],
                          "start": 429,
                          "end": 455
                        },
                        "start": 427,
                        "end": 455
                      },
                      "start": 425,
                      "end": 455
                    },
                    "start": 418,
                    "end": 455
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 458,
                    "end": 460
                  },
                  "definite": false,
                  "start": 418,
                  "end": 460
                }
              ],
              "declare": false,
              "start": 412,
              "end": 461
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 405,
            "end": 461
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 487,
                      "end": 494
                    },
                    "start": 485,
                    "end": 494
                  },
                  "start": 481,
                  "end": 494
                },
                "init": null,
                "definite": false,
                "start": 481,
                "end": 494
              }
            ],
            "declare": true,
            "start": 467,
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 518,
                        "end": 520
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 521,
                                "end": 527
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 530,
                                "end": 536
                              }
                            ],
                            "start": 521,
                            "end": 536
                          }
                        ],
                        "start": 520,
                        "end": 537
                      },
                      "start": 518,
                      "end": 537
                    },
                    "start": 516,
                    "end": 537
                  },
                  "start": 514,
                  "end": 537
                },
                "init": null,
                "definite": false,
                "start": 514,
                "end": 537
              }
            ],
            "declare": true,
            "start": 500,
            "end": 538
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 561,
                        "end": 563
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 564,
                            "end": 570
                          }
                        ],
                        "start": 563,
                        "end": 571
                      },
                      "start": 561,
                      "end": 571
                    },
                    "start": 559,
                    "end": 571
                  },
                  "start": 557,
                  "end": 571
                },
                "init": null,
                "definite": false,
                "start": 557,
                "end": 571
              }
            ],
            "declare": true,
            "start": 543,
            "end": 572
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 597,
                          "end": 599
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSStringKeyword",
                              "start": 600,
                              "end": 606
                            }
                          ],
                          "start": 599,
                          "end": 607
                        },
                        "start": 597,
                        "end": 607
                      },
                      "start": 595,
                      "end": 607
                    },
                    "start": 590,
                    "end": 607
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 610,
                    "end": 612
                  },
                  "definite": false,
                  "start": 590,
                  "end": 612
                }
              ],
              "declare": false,
              "start": 584,
              "end": 613
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 577,
            "end": 613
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 631,
                    "end": 632
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 635,
                      "end": 639
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 642,
                      "end": 644
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 647,
                      "end": 649
                    },
                    "start": 635,
                    "end": 649
                  },
                  "definite": false,
                  "start": 631,
                  "end": 649
                }
              ],
              "declare": false,
              "start": 625,
              "end": 650
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 618,
            "end": 650
          }
        ],
        "start": 264,
        "end": 652
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 236,
      "end": 652
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ContravariantFunction",
        "optional": false,
        "typeAnnotation": null,
        "start": 664,
        "end": 685
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 702,
              "end": 704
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
                    "start": 705,
                    "end": 706
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 705,
                  "end": 706
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 708,
                    "end": 709
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 708,
                  "end": 709
                }
              ],
              "start": 704,
              "end": 710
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 713,
                    "end": 717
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
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 721,
                        "end": 723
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
                              "start": 724,
                              "end": 725
                            },
                            "typeArguments": null,
                            "start": 724,
                            "end": 725
                          }
                        ],
                        "start": 723,
                        "end": 726
                      },
                      "start": 721,
                      "end": 726
                    },
                    "start": 719,
                    "end": 726
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 713,
                  "end": 727
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": false,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "accept",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 728,
                    "end": 734
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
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
                                "name": "U",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 740,
                                "end": 741
                              },
                              "typeArguments": null,
                              "start": 740,
                              "end": 741
                            },
                            "start": 738,
                            "end": 741
                          },
                          "start": 737,
                          "end": 741
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 746,
                          "end": 750
                        },
                        "start": 743,
                        "end": 750
                      },
                      "start": 736,
                      "end": 750
                    },
                    "start": 734,
                    "end": 750
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 728,
                  "end": 751
                }
              ],
              "start": 711,
              "end": 753
            },
            "declare": false,
            "start": 692,
            "end": 753
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 768,
              "end": 770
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
                    "start": 771,
                    "end": 772
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 771,
                  "end": 772
                }
              ],
              "start": 770,
              "end": 773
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 776,
                    "end": 780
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
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 784,
                        "end": 786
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
                              "start": 787,
                              "end": 788
                            },
                            "typeArguments": null,
                            "start": 787,
                            "end": 788
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 790,
                              "end": 791
                            },
                            "typeArguments": null,
                            "start": 790,
                            "end": 791
                          }
                        ],
                        "start": 786,
                        "end": 792
                      },
                      "start": 784,
                      "end": 792
                    },
                    "start": 782,
                    "end": 792
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 776,
                  "end": 793
                }
              ],
              "start": 774,
              "end": 795
            },
            "declare": false,
            "start": 758,
            "end": 795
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 819,
                        "end": 821
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNeverKeyword",
                            "start": 822,
                            "end": 827
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 829,
                                "end": 835
                              },
                              {
                                "type": "TSBooleanKeyword",
                                "start": 838,
                                "end": 845
                              }
                            ],
                            "start": 829,
                            "end": 845
                          }
                        ],
                        "start": 821,
                        "end": 846
                      },
                      "start": 819,
                      "end": 846
                    },
                    "start": 817,
                    "end": 846
                  },
                  "start": 815,
                  "end": 846
                },
                "init": null,
                "definite": false,
                "start": 815,
                "end": 846
              }
            ],
            "declare": true,
            "start": 801,
            "end": 847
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 874,
                          "end": 876
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNeverKeyword",
                              "start": 877,
                              "end": 882
                            },
                            {
                              "type": "TSStringKeyword",
                              "start": 884,
                              "end": 890
                            }
                          ],
                          "start": 876,
                          "end": 891
                        },
                        "start": 874,
                        "end": 891
                      },
                      "start": 872,
                      "end": 891
                    },
                    "start": 865,
                    "end": 891
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 894,
                    "end": 896
                  },
                  "definite": false,
                  "start": 865,
                  "end": 896
                }
              ],
              "declare": false,
              "start": 859,
              "end": 897
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 852,
            "end": 897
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 923,
                      "end": 930
                    },
                    "start": 921,
                    "end": 930
                  },
                  "start": 917,
                  "end": 930
                },
                "init": null,
                "definite": false,
                "start": 917,
                "end": 930
              }
            ],
            "declare": true,
            "start": 903,
            "end": 931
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 954,
                        "end": 956
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 957,
                            "end": 963
                          }
                        ],
                        "start": 956,
                        "end": 964
                      },
                      "start": 954,
                      "end": 964
                    },
                    "start": 952,
                    "end": 964
                  },
                  "start": 950,
                  "end": 964
                },
                "init": null,
                "definite": false,
                "start": 950,
                "end": 964
              }
            ],
            "declare": true,
            "start": 936,
            "end": 965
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 988,
                        "end": 990
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 991,
                                "end": 997
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 1000,
                                "end": 1006
                              }
                            ],
                            "start": 991,
                            "end": 1006
                          }
                        ],
                        "start": 990,
                        "end": 1007
                      },
                      "start": 988,
                      "end": 1007
                    },
                    "start": 986,
                    "end": 1007
                  },
                  "start": 984,
                  "end": 1007
                },
                "init": null,
                "definite": false,
                "start": 984,
                "end": 1007
              }
            ],
            "declare": true,
            "start": 970,
            "end": 1008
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1033,
                          "end": 1035
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 1036,
                                  "end": 1042
                                },
                                {
                                  "type": "TSNumberKeyword",
                                  "start": 1045,
                                  "end": 1051
                                }
                              ],
                              "start": 1036,
                              "end": 1051
                            }
                          ],
                          "start": 1035,
                          "end": 1052
                        },
                        "start": 1033,
                        "end": 1052
                      },
                      "start": 1031,
                      "end": 1052
                    },
                    "start": 1026,
                    "end": 1052
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1055,
                    "end": 1057
                  },
                  "definite": false,
                  "start": 1026,
                  "end": 1057
                }
              ],
              "declare": false,
              "start": 1020,
              "end": 1058
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1013,
            "end": 1058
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1076,
                    "end": 1077
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1080,
                      "end": 1084
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1087,
                      "end": 1089
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1092,
                      "end": 1094
                    },
                    "start": 1080,
                    "end": 1094
                  },
                  "definite": false,
                  "start": 1076,
                  "end": 1094
                }
              ],
              "declare": false,
              "start": 1070,
              "end": 1095
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1063,
            "end": 1095
          }
        ],
        "start": 686,
        "end": 1097
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 654,
      "end": 1097
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "CallbackMethod",
        "optional": false,
        "typeAnnotation": null,
        "start": 1109,
        "end": 1123
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 1140,
              "end": 1142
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
                    "start": 1143,
                    "end": 1144
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1143,
                  "end": 1144
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1146,
                    "end": 1147
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1146,
                  "end": 1147
                }
              ],
              "start": 1142,
              "end": 1148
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1151,
                    "end": 1155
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
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1159,
                        "end": 1161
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
                              "start": 1162,
                              "end": 1163
                            },
                            "typeArguments": null,
                            "start": 1162,
                            "end": 1163
                          }
                        ],
                        "start": 1161,
                        "end": 1164
                      },
                      "start": 1159,
                      "end": 1164
                    },
                    "start": 1157,
                    "end": 1164
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1151,
                  "end": 1165
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "on",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1166,
                    "end": 1168
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "fn",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSFunctionType",
                          "typeParameters": null,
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
                                    "start": 1177,
                                    "end": 1178
                                  },
                                  "typeArguments": null,
                                  "start": 1177,
                                  "end": 1178
                                },
                                "start": 1175,
                                "end": 1178
                              },
                              "start": 1174,
                              "end": 1178
                            }
                          ],
                          "returnType": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSVoidKeyword",
                              "start": 1183,
                              "end": 1187
                            },
                            "start": 1180,
                            "end": 1187
                          },
                          "start": 1173,
                          "end": 1187
                        },
                        "start": 1171,
                        "end": 1187
                      },
                      "start": 1169,
                      "end": 1187
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSVoidKeyword",
                      "start": 1190,
                      "end": 1194
                    },
                    "start": 1188,
                    "end": 1194
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1166,
                  "end": 1195
                }
              ],
              "start": 1149,
              "end": 1197
            },
            "declare": false,
            "start": 1130,
            "end": 1197
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 1212,
              "end": 1214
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
                    "start": 1215,
                    "end": 1216
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1215,
                  "end": 1216
                }
              ],
              "start": 1214,
              "end": 1217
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1220,
                    "end": 1224
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1226,
                        "end": 1228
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
                              "start": 1229,
                              "end": 1230
                            },
                            "typeArguments": null,
                            "start": 1229,
                            "end": 1230
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1232,
                              "end": 1233
                            },
                            "typeArguments": null,
                            "start": 1232,
                            "end": 1233
                          }
                        ],
                        "start": 1228,
                        "end": 1234
                      },
                      "start": 1226,
                      "end": 1234
                    },
                    "start": 1224,
                    "end": 1234
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 1220,
                  "end": 1235
                }
              ],
              "start": 1218,
              "end": 1237
            },
            "declare": false,
            "start": 1202,
            "end": 1237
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1261,
                        "end": 1263
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 1264,
                            "end": 1270
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 1272,
                            "end": 1278
                          }
                        ],
                        "start": 1263,
                        "end": 1279
                      },
                      "start": 1261,
                      "end": 1279
                    },
                    "start": 1259,
                    "end": 1279
                  },
                  "start": 1257,
                  "end": 1279
                },
                "init": null,
                "definite": false,
                "start": 1257,
                "end": 1279
              }
            ],
            "declare": true,
            "start": 1243,
            "end": 1280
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1307,
                          "end": 1309
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSNumberKeyword",
                              "start": 1310,
                              "end": 1316
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 1318,
                                  "end": 1324
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 1327,
                                  "end": 1334
                                }
                              ],
                              "start": 1318,
                              "end": 1334
                            }
                          ],
                          "start": 1309,
                          "end": 1335
                        },
                        "start": 1307,
                        "end": 1335
                      },
                      "start": 1305,
                      "end": 1335
                    },
                    "start": 1298,
                    "end": 1335
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1338,
                    "end": 1340
                  },
                  "definite": false,
                  "start": 1298,
                  "end": 1340
                }
              ],
              "declare": false,
              "start": 1292,
              "end": 1341
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 1367,
                      "end": 1374
                    },
                    "start": 1365,
                    "end": 1374
                  },
                  "start": 1361,
                  "end": 1374
                },
                "init": null,
                "definite": false,
                "start": 1361,
                "end": 1374
              }
            ],
            "declare": true,
            "start": 1347,
            "end": 1375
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1398,
                        "end": 1400
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 1401,
                            "end": 1407
                          }
                        ],
                        "start": 1400,
                        "end": 1408
                      },
                      "start": 1398,
                      "end": 1408
                    },
                    "start": 1396,
                    "end": 1408
                  },
                  "start": 1394,
                  "end": 1408
                },
                "init": null,
                "definite": false,
                "start": 1394,
                "end": 1408
              }
            ],
            "declare": true,
            "start": 1380,
            "end": 1409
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1432,
                        "end": 1434
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 1435,
                            "end": 1441
                          }
                        ],
                        "start": 1434,
                        "end": 1442
                      },
                      "start": 1432,
                      "end": 1442
                    },
                    "start": 1430,
                    "end": 1442
                  },
                  "start": 1428,
                  "end": 1442
                },
                "init": null,
                "definite": false,
                "start": 1428,
                "end": 1442
              }
            ],
            "declare": true,
            "start": 1414,
            "end": 1443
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1468,
                          "end": 1470
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSStringKeyword",
                              "start": 1471,
                              "end": 1477
                            }
                          ],
                          "start": 1470,
                          "end": 1478
                        },
                        "start": 1468,
                        "end": 1478
                      },
                      "start": 1466,
                      "end": 1478
                    },
                    "start": 1461,
                    "end": 1478
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1481,
                    "end": 1483
                  },
                  "definite": false,
                  "start": 1461,
                  "end": 1483
                }
              ],
              "declare": false,
              "start": 1455,
              "end": 1484
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1448,
            "end": 1484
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1502,
                    "end": 1503
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1506,
                      "end": 1510
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1513,
                      "end": 1515
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1518,
                      "end": 1520
                    },
                    "start": 1506,
                    "end": 1520
                  },
                  "definite": false,
                  "start": 1502,
                  "end": 1520
                }
              ],
              "declare": false,
              "start": 1496,
              "end": 1521
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1489,
            "end": 1521
          }
        ],
        "start": 1124,
        "end": 1523
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 1099,
      "end": 1523
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ExplicitIn",
        "optional": false,
        "typeAnnotation": null,
        "start": 1535,
        "end": 1545
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 1562,
              "end": 1564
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
                    "start": 1565,
                    "end": 1566
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1565,
                  "end": 1566
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1571,
                    "end": 1572
                  },
                  "constraint": null,
                  "default": null,
                  "in": true,
                  "out": false,
                  "const": false,
                  "start": 1568,
                  "end": 1572
                }
              ],
              "start": 1564,
              "end": 1573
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1576,
                    "end": 1580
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
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1584,
                        "end": 1586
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
                              "start": 1587,
                              "end": 1588
                            },
                            "typeArguments": null,
                            "start": 1587,
                            "end": 1588
                          }
                        ],
                        "start": 1586,
                        "end": 1589
                      },
                      "start": 1584,
                      "end": 1589
                    },
                    "start": 1582,
                    "end": 1589
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1576,
                  "end": 1590
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "value",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1591,
                    "end": 1596
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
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
                            "name": "U",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1600,
                            "end": 1601
                          },
                          "typeArguments": null,
                          "start": 1600,
                          "end": 1601
                        },
                        "start": 1598,
                        "end": 1601
                      },
                      "start": 1597,
                      "end": 1601
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSVoidKeyword",
                      "start": 1604,
                      "end": 1608
                    },
                    "start": 1602,
                    "end": 1608
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1591,
                  "end": 1609
                }
              ],
              "start": 1574,
              "end": 1611
            },
            "declare": false,
            "start": 1552,
            "end": 1611
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 1626,
              "end": 1628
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
                    "start": 1629,
                    "end": 1630
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1629,
                  "end": 1630
                }
              ],
              "start": 1628,
              "end": 1631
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1634,
                    "end": 1638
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
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1642,
                        "end": 1644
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
                              "start": 1645,
                              "end": 1646
                            },
                            "typeArguments": null,
                            "start": 1645,
                            "end": 1646
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1648,
                              "end": 1649
                            },
                            "typeArguments": null,
                            "start": 1648,
                            "end": 1649
                          }
                        ],
                        "start": 1644,
                        "end": 1650
                      },
                      "start": 1642,
                      "end": 1650
                    },
                    "start": 1640,
                    "end": 1650
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1634,
                  "end": 1651
                }
              ],
              "start": 1632,
              "end": 1653
            },
            "declare": false,
            "start": 1616,
            "end": 1653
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1677,
                        "end": 1679
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 1680,
                            "end": 1686
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 1688,
                                "end": 1694
                              },
                              {
                                "type": "TSBooleanKeyword",
                                "start": 1697,
                                "end": 1704
                              }
                            ],
                            "start": 1688,
                            "end": 1704
                          }
                        ],
                        "start": 1679,
                        "end": 1705
                      },
                      "start": 1677,
                      "end": 1705
                    },
                    "start": 1675,
                    "end": 1705
                  },
                  "start": 1673,
                  "end": 1705
                },
                "init": null,
                "definite": false,
                "start": 1673,
                "end": 1705
              }
            ],
            "declare": true,
            "start": 1659,
            "end": 1706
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1733,
                          "end": 1735
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSStringKeyword",
                              "start": 1736,
                              "end": 1742
                            },
                            {
                              "type": "TSStringKeyword",
                              "start": 1744,
                              "end": 1750
                            }
                          ],
                          "start": 1735,
                          "end": 1751
                        },
                        "start": 1733,
                        "end": 1751
                      },
                      "start": 1731,
                      "end": 1751
                    },
                    "start": 1724,
                    "end": 1751
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1754,
                    "end": 1756
                  },
                  "definite": false,
                  "start": 1724,
                  "end": 1756
                }
              ],
              "declare": false,
              "start": 1718,
              "end": 1757
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1711,
            "end": 1757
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 1783,
                      "end": 1790
                    },
                    "start": 1781,
                    "end": 1790
                  },
                  "start": 1777,
                  "end": 1790
                },
                "init": null,
                "definite": false,
                "start": 1777,
                "end": 1790
              }
            ],
            "declare": true,
            "start": 1763,
            "end": 1791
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1814,
                        "end": 1816
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 1817,
                            "end": 1823
                          }
                        ],
                        "start": 1816,
                        "end": 1824
                      },
                      "start": 1814,
                      "end": 1824
                    },
                    "start": 1812,
                    "end": 1824
                  },
                  "start": 1810,
                  "end": 1824
                },
                "init": null,
                "definite": false,
                "start": 1810,
                "end": 1824
              }
            ],
            "declare": true,
            "start": 1796,
            "end": 1825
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1848,
                        "end": 1850
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 1851,
                                "end": 1857
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 1860,
                                "end": 1866
                              }
                            ],
                            "start": 1851,
                            "end": 1866
                          }
                        ],
                        "start": 1850,
                        "end": 1867
                      },
                      "start": 1848,
                      "end": 1867
                    },
                    "start": 1846,
                    "end": 1867
                  },
                  "start": 1844,
                  "end": 1867
                },
                "init": null,
                "definite": false,
                "start": 1844,
                "end": 1867
              }
            ],
            "declare": true,
            "start": 1830,
            "end": 1868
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1893,
                          "end": 1895
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 1896,
                                  "end": 1902
                                },
                                {
                                  "type": "TSNumberKeyword",
                                  "start": 1905,
                                  "end": 1911
                                }
                              ],
                              "start": 1896,
                              "end": 1911
                            }
                          ],
                          "start": 1895,
                          "end": 1912
                        },
                        "start": 1893,
                        "end": 1912
                      },
                      "start": 1891,
                      "end": 1912
                    },
                    "start": 1886,
                    "end": 1912
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1915,
                    "end": 1917
                  },
                  "definite": false,
                  "start": 1886,
                  "end": 1917
                }
              ],
              "declare": false,
              "start": 1880,
              "end": 1918
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1873,
            "end": 1918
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1936,
                    "end": 1937
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1940,
                      "end": 1944
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1947,
                      "end": 1949
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1952,
                      "end": 1954
                    },
                    "start": 1940,
                    "end": 1954
                  },
                  "definite": false,
                  "start": 1936,
                  "end": 1954
                }
              ],
              "declare": false,
              "start": 1930,
              "end": 1955
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 1923,
            "end": 1955
          }
        ],
        "start": 1546,
        "end": 1957
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 1525,
      "end": 1957
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "SwappedSelfReference",
        "optional": false,
        "typeAnnotation": null,
        "start": 1969,
        "end": 1989
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 2006,
              "end": 2008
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
                    "start": 2009,
                    "end": 2010
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2009,
                  "end": 2010
                }
              ],
              "start": 2008,
              "end": 2011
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2014,
                    "end": 2018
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
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2022,
                        "end": 2024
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
                                  "start": 2025,
                                  "end": 2026
                                },
                                "typeArguments": null,
                                "start": 2025,
                                "end": 2026
                              },
                              {
                                "type": "TSNullKeyword",
                                "start": 2029,
                                "end": 2033
                              }
                            ],
                            "start": 2025,
                            "end": 2033
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 2035,
                              "end": 2036
                            },
                            "typeArguments": null,
                            "start": 2035,
                            "end": 2036
                          }
                        ],
                        "start": 2024,
                        "end": 2037
                      },
                      "start": 2022,
                      "end": 2037
                    },
                    "start": 2020,
                    "end": 2037
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 2014,
                  "end": 2038
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": true,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "value",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2048,
                    "end": 2053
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
                        "start": 2055,
                        "end": 2056
                      },
                      "typeArguments": null,
                      "start": 2055,
                      "end": 2056
                    },
                    "start": 2053,
                    "end": 2056
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2039,
                  "end": 2057
                }
              ],
              "start": 2012,
              "end": 2059
            },
            "declare": false,
            "start": 1996,
            "end": 2059
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 2074,
              "end": 2076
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
                    "start": 2077,
                    "end": 2078
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2077,
                  "end": 2078
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2080,
                    "end": 2081
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2080,
                  "end": 2081
                }
              ],
              "start": 2076,
              "end": 2082
            },
            "extends": [],
            "body": {
              "type": "TSInterfaceBody",
              "body": [
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": true,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2094,
                    "end": 2098
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2100,
                        "end": 2102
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
                                  "name": "U",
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
                                "type": "TSNullKeyword",
                                "start": 2107,
                                "end": 2111
                              }
                            ],
                            "start": 2103,
                            "end": 2111
                          }
                        ],
                        "start": 2102,
                        "end": 2112
                      },
                      "start": 2100,
                      "end": 2112
                    },
                    "start": 2098,
                    "end": 2112
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2085,
                  "end": 2113
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "extra",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2114,
                    "end": 2119
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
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
                            "name": "G1",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 2123,
                            "end": 2125
                          },
                          "typeArguments": {
                            "type": "TSTypeParameterInstantiation",
                            "params": [
                              {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "U",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 2126,
                                  "end": 2127
                                },
                                "typeArguments": null,
                                "start": 2126,
                                "end": 2127
                              },
                              {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "T",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 2129,
                                  "end": 2130
                                },
                                "typeArguments": null,
                                "start": 2129,
                                "end": 2130
                              }
                            ],
                            "start": 2125,
                            "end": 2131
                          },
                          "start": 2123,
                          "end": 2131
                        },
                        "start": 2121,
                        "end": 2131
                      },
                      "start": 2120,
                      "end": 2131
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSVoidKeyword",
                      "start": 2134,
                      "end": 2138
                    },
                    "start": 2132,
                    "end": 2138
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 2114,
                  "end": 2139
                }
              ],
              "start": 2083,
              "end": 2141
            },
            "declare": false,
            "start": 2064,
            "end": 2141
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2165,
                        "end": 2167
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 2168,
                            "end": 2174
                          }
                        ],
                        "start": 2167,
                        "end": 2175
                      },
                      "start": 2165,
                      "end": 2175
                    },
                    "start": 2163,
                    "end": 2175
                  },
                  "start": 2161,
                  "end": 2175
                },
                "init": null,
                "definite": false,
                "start": 2161,
                "end": 2175
              }
            ],
            "declare": true,
            "start": 2147,
            "end": 2176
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2203,
                          "end": 2205
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 2206,
                                  "end": 2212
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 2215,
                                  "end": 2222
                                }
                              ],
                              "start": 2206,
                              "end": 2222
                            }
                          ],
                          "start": 2205,
                          "end": 2223
                        },
                        "start": 2203,
                        "end": 2223
                      },
                      "start": 2201,
                      "end": 2223
                    },
                    "start": 2194,
                    "end": 2223
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2226,
                    "end": 2228
                  },
                  "definite": false,
                  "start": 2194,
                  "end": 2228
                }
              ],
              "declare": false,
              "start": 2188,
              "end": 2229
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 2181,
            "end": 2229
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 2255,
                      "end": 2262
                    },
                    "start": 2253,
                    "end": 2262
                  },
                  "start": 2249,
                  "end": 2262
                },
                "init": null,
                "definite": false,
                "start": 2249,
                "end": 2262
              }
            ],
            "declare": true,
            "start": 2235,
            "end": 2263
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2286,
                        "end": 2288
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 2289,
                                "end": 2295
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 2298,
                                "end": 2304
                              }
                            ],
                            "start": 2289,
                            "end": 2304
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 2306,
                                "end": 2312
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 2315,
                                "end": 2321
                              }
                            ],
                            "start": 2306,
                            "end": 2321
                          }
                        ],
                        "start": 2288,
                        "end": 2322
                      },
                      "start": 2286,
                      "end": 2322
                    },
                    "start": 2284,
                    "end": 2322
                  },
                  "start": 2282,
                  "end": 2322
                },
                "init": null,
                "definite": false,
                "start": 2282,
                "end": 2322
              }
            ],
            "declare": true,
            "start": 2268,
            "end": 2323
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2346,
                        "end": 2348
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 2349,
                                "end": 2355
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 2358,
                                "end": 2364
                              }
                            ],
                            "start": 2349,
                            "end": 2364
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 2366,
                            "end": 2372
                          }
                        ],
                        "start": 2348,
                        "end": 2373
                      },
                      "start": 2346,
                      "end": 2373
                    },
                    "start": 2344,
                    "end": 2373
                  },
                  "start": 2342,
                  "end": 2373
                },
                "init": null,
                "definite": false,
                "start": 2342,
                "end": 2373
              }
            ],
            "declare": true,
            "start": 2328,
            "end": 2374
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2399,
                          "end": 2401
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 2402,
                                  "end": 2408
                                },
                                {
                                  "type": "TSNumberKeyword",
                                  "start": 2411,
                                  "end": 2417
                                }
                              ],
                              "start": 2402,
                              "end": 2417
                            },
                            {
                              "type": "TSStringKeyword",
                              "start": 2419,
                              "end": 2425
                            }
                          ],
                          "start": 2401,
                          "end": 2426
                        },
                        "start": 2399,
                        "end": 2426
                      },
                      "start": 2397,
                      "end": 2426
                    },
                    "start": 2392,
                    "end": 2426
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2429,
                    "end": 2431
                  },
                  "definite": false,
                  "start": 2392,
                  "end": 2431
                }
              ],
              "declare": false,
              "start": 2386,
              "end": 2432
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 2379,
            "end": 2432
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2450,
                    "end": 2451
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2454,
                      "end": 2458
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2461,
                      "end": 2463
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2466,
                      "end": 2468
                    },
                    "start": 2454,
                    "end": 2468
                  },
                  "definite": false,
                  "start": 2450,
                  "end": 2468
                }
              ],
              "declare": false,
              "start": 2444,
              "end": 2469
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 2437,
            "end": 2469
          }
        ],
        "start": 1990,
        "end": 2471
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 1959,
      "end": 2471
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "UnionProperty",
        "optional": false,
        "typeAnnotation": null,
        "start": 2483,
        "end": 2496
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSTypeAliasDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 2508,
              "end": 2510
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
                    "start": 2511,
                    "end": 2512
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2511,
                  "end": 2512
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2514,
                    "end": 2515
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2514,
                  "end": 2515
                }
              ],
              "start": 2510,
              "end": 2516
            },
            "typeAnnotation": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2521,
                    "end": 2525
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
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2529,
                        "end": 2531
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "U",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 2532,
                              "end": 2533
                            },
                            "typeArguments": null,
                            "start": 2532,
                            "end": 2533
                          }
                        ],
                        "start": 2531,
                        "end": 2534
                      },
                      "start": 2529,
                      "end": 2534
                    },
                    "start": 2527,
                    "end": 2534
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 2521,
                  "end": 2535
                },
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
                    "start": 2536,
                    "end": 2541
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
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
                            "start": 2543,
                            "end": 2544
                          },
                          "typeArguments": null,
                          "start": 2543,
                          "end": 2544
                        },
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "U",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 2547,
                            "end": 2548
                          },
                          "typeArguments": null,
                          "start": 2547,
                          "end": 2548
                        }
                      ],
                      "start": 2543,
                      "end": 2548
                    },
                    "start": 2541,
                    "end": 2548
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2536,
                  "end": 2549
                }
              ],
              "start": 2519,
              "end": 2551
            },
            "declare": false,
            "start": 2503,
            "end": 2552
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 2567,
              "end": 2569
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
                    "start": 2570,
                    "end": 2571
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2570,
                  "end": 2571
                }
              ],
              "start": 2569,
              "end": 2572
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2575,
                    "end": 2579
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2581,
                        "end": 2583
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
                              "start": 2584,
                              "end": 2585
                            },
                            "typeArguments": null,
                            "start": 2584,
                            "end": 2585
                          },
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
                                  "start": 2587,
                                  "end": 2588
                                },
                                "typeArguments": null,
                                "start": 2587,
                                "end": 2588
                              },
                              {
                                "type": "TSNullKeyword",
                                "start": 2591,
                                "end": 2595
                              }
                            ],
                            "start": 2587,
                            "end": 2595
                          }
                        ],
                        "start": 2583,
                        "end": 2596
                      },
                      "start": 2581,
                      "end": 2596
                    },
                    "start": 2579,
                    "end": 2596
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 2575,
                  "end": 2597
                }
              ],
              "start": 2573,
              "end": 2599
            },
            "declare": false,
            "start": 2557,
            "end": 2599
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2623,
                        "end": 2625
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 2626,
                            "end": 2632
                          },
                          {
                            "type": "TSBooleanKeyword",
                            "start": 2634,
                            "end": 2641
                          }
                        ],
                        "start": 2625,
                        "end": 2642
                      },
                      "start": 2623,
                      "end": 2642
                    },
                    "start": 2621,
                    "end": 2642
                  },
                  "start": 2619,
                  "end": 2642
                },
                "init": null,
                "definite": false,
                "start": 2619,
                "end": 2642
              }
            ],
            "declare": true,
            "start": 2605,
            "end": 2643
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2670,
                          "end": 2672
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 2673,
                                  "end": 2679
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 2682,
                                  "end": 2689
                                }
                              ],
                              "start": 2673,
                              "end": 2689
                            },
                            {
                              "type": "TSBooleanKeyword",
                              "start": 2691,
                              "end": 2698
                            }
                          ],
                          "start": 2672,
                          "end": 2699
                        },
                        "start": 2670,
                        "end": 2699
                      },
                      "start": 2668,
                      "end": 2699
                    },
                    "start": 2661,
                    "end": 2699
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2702,
                    "end": 2704
                  },
                  "definite": false,
                  "start": 2661,
                  "end": 2704
                }
              ],
              "declare": false,
              "start": 2655,
              "end": 2705
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 2648,
            "end": 2705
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 2731,
                      "end": 2738
                    },
                    "start": 2729,
                    "end": 2738
                  },
                  "start": 2725,
                  "end": 2738
                },
                "init": null,
                "definite": false,
                "start": 2725,
                "end": 2738
              }
            ],
            "declare": true,
            "start": 2711,
            "end": 2739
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2762,
                        "end": 2764
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSStringKeyword",
                                "start": 2765,
                                "end": 2771
                              },
                              {
                                "type": "TSNumberKeyword",
                                "start": 2774,
                                "end": 2780
                              }
                            ],
                            "start": 2765,
                            "end": 2780
                          }
                        ],
                        "start": 2764,
                        "end": 2781
                      },
                      "start": 2762,
                      "end": 2781
                    },
                    "start": 2760,
                    "end": 2781
                  },
                  "start": 2758,
                  "end": 2781
                },
                "init": null,
                "definite": false,
                "start": 2758,
                "end": 2781
              }
            ],
            "declare": true,
            "start": 2744,
            "end": 2782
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2805,
                        "end": 2807
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 2808,
                            "end": 2814
                          }
                        ],
                        "start": 2807,
                        "end": 2815
                      },
                      "start": 2805,
                      "end": 2815
                    },
                    "start": 2803,
                    "end": 2815
                  },
                  "start": 2801,
                  "end": 2815
                },
                "init": null,
                "definite": false,
                "start": 2801,
                "end": 2815
              }
            ],
            "declare": true,
            "start": 2787,
            "end": 2816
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2841,
                          "end": 2843
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSStringKeyword",
                              "start": 2844,
                              "end": 2850
                            }
                          ],
                          "start": 2843,
                          "end": 2851
                        },
                        "start": 2841,
                        "end": 2851
                      },
                      "start": 2839,
                      "end": 2851
                    },
                    "start": 2834,
                    "end": 2851
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2854,
                    "end": 2856
                  },
                  "definite": false,
                  "start": 2834,
                  "end": 2856
                }
              ],
              "declare": false,
              "start": 2828,
              "end": 2857
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 2821,
            "end": 2857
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2875,
                    "end": 2876
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2879,
                      "end": 2883
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2886,
                      "end": 2888
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2891,
                      "end": 2893
                    },
                    "start": 2879,
                    "end": 2893
                  },
                  "definite": false,
                  "start": 2875,
                  "end": 2893
                }
              ],
              "declare": false,
              "start": 2869,
              "end": 2894
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 2862,
            "end": 2894
          }
        ],
        "start": 2497,
        "end": 2896
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 2473,
      "end": 2896
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "ThreeTypes",
        "optional": false,
        "typeAnnotation": null,
        "start": 2908,
        "end": 2918
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 2935,
              "end": 2937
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
                    "start": 2938,
                    "end": 2939
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2938,
                  "end": 2939
                }
              ],
              "start": 2937,
              "end": 2940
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2943,
                    "end": 2947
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
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2951,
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
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 2954,
                              "end": 2955
                            },
                            "typeArguments": null,
                            "start": 2954,
                            "end": 2955
                          }
                        ],
                        "start": 2953,
                        "end": 2956
                      },
                      "start": 2951,
                      "end": 2956
                    },
                    "start": 2949,
                    "end": 2956
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 2943,
                  "end": 2957
                },
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "value",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2958,
                    "end": 2963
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
                        "name": "T",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2967,
                        "end": 2968
                      },
                      "typeArguments": null,
                      "start": 2967,
                      "end": 2968
                    },
                    "start": 2965,
                    "end": 2968
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 2958,
                  "end": 2969
                }
              ],
              "start": 2941,
              "end": 2971
            },
            "declare": false,
            "start": 2925,
            "end": 2971
          },
          {
            "type": "TSTypeAliasDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 2981,
              "end": 2983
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
                    "start": 2984,
                    "end": 2985
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 2984,
                  "end": 2985
                }
              ],
              "start": 2983,
              "end": 2986
            },
            "typeAnnotation": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2991,
                    "end": 2995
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
                        "name": "G2",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2999,
                        "end": 3001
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
                              "start": 3002,
                              "end": 3003
                            },
                            "typeArguments": null,
                            "start": 3002,
                            "end": 3003
                          }
                        ],
                        "start": 3001,
                        "end": 3004
                      },
                      "start": 2999,
                      "end": 3004
                    },
                    "start": 2997,
                    "end": 3004
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 2991,
                  "end": 3005
                }
              ],
              "start": 2989,
              "end": 3007
            },
            "declare": false,
            "start": 2976,
            "end": 3008
          },
          {
            "type": "TSTypeAliasDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G2",
              "optional": false,
              "typeAnnotation": null,
              "start": 3018,
              "end": 3020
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
                    "start": 3021,
                    "end": 3022
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3021,
                  "end": 3022
                }
              ],
              "start": 3020,
              "end": 3023
            },
            "typeAnnotation": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3028,
                    "end": 3032
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": null,
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "fn",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSFunctionType",
                          "typeParameters": null,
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
                                    "name": "G0",
                                    "optional": false,
                                    "typeAnnotation": null,
                                    "start": 3041,
                                    "end": 3043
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
                                              "start": 3044,
                                              "end": 3045
                                            },
                                            "typeArguments": null,
                                            "start": 3044,
                                            "end": 3045
                                          },
                                          {
                                            "type": "TSNullKeyword",
                                            "start": 3048,
                                            "end": 3052
                                          }
                                        ],
                                        "start": 3044,
                                        "end": 3052
                                      }
                                    ],
                                    "start": 3043,
                                    "end": 3053
                                  },
                                  "start": 3041,
                                  "end": 3053
                                },
                                "start": 3039,
                                "end": 3053
                              },
                              "start": 3038,
                              "end": 3053
                            }
                          ],
                          "returnType": {
                            "type": "TSTypeAnnotation",
                            "typeAnnotation": {
                              "type": "TSVoidKeyword",
                              "start": 3058,
                              "end": 3062
                            },
                            "start": 3055,
                            "end": 3062
                          },
                          "start": 3037,
                          "end": 3062
                        },
                        "start": 3035,
                        "end": 3062
                      },
                      "start": 3033,
                      "end": 3062
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSVoidKeyword",
                      "start": 3065,
                      "end": 3069
                    },
                    "start": 3063,
                    "end": 3069
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 3028,
                  "end": 3070
                }
              ],
              "start": 3026,
              "end": 3072
            },
            "declare": false,
            "start": 3013,
            "end": 3073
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3097,
                        "end": 3099
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 3100,
                            "end": 3106
                          }
                        ],
                        "start": 3099,
                        "end": 3107
                      },
                      "start": 3097,
                      "end": 3107
                    },
                    "start": 3095,
                    "end": 3107
                  },
                  "start": 3093,
                  "end": 3107
                },
                "init": null,
                "definite": false,
                "start": 3093,
                "end": 3107
              }
            ],
            "declare": true,
            "start": 3079,
            "end": 3108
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 3135,
                          "end": 3137
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 3138,
                                  "end": 3144
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 3147,
                                  "end": 3154
                                }
                              ],
                              "start": 3138,
                              "end": 3154
                            }
                          ],
                          "start": 3137,
                          "end": 3155
                        },
                        "start": 3135,
                        "end": 3155
                      },
                      "start": 3133,
                      "end": 3155
                    },
                    "start": 3126,
                    "end": 3155
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3158,
                    "end": 3160
                  },
                  "definite": false,
                  "start": 3126,
                  "end": 3160
                }
              ],
              "declare": false,
              "start": 3120,
              "end": 3161
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 3113,
            "end": 3161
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 3187,
                      "end": 3194
                    },
                    "start": 3185,
                    "end": 3194
                  },
                  "start": 3181,
                  "end": 3194
                },
                "init": null,
                "definite": false,
                "start": 3181,
                "end": 3194
              }
            ],
            "declare": true,
            "start": 3167,
            "end": 3195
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3218,
                        "end": 3220
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 3221,
                            "end": 3227
                          }
                        ],
                        "start": 3220,
                        "end": 3228
                      },
                      "start": 3218,
                      "end": 3228
                    },
                    "start": 3216,
                    "end": 3228
                  },
                  "start": 3214,
                  "end": 3228
                },
                "init": null,
                "definite": false,
                "start": 3214,
                "end": 3228
              }
            ],
            "declare": true,
            "start": 3200,
            "end": 3229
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3252,
                        "end": 3254
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSBooleanKeyword",
                            "start": 3255,
                            "end": 3262
                          }
                        ],
                        "start": 3254,
                        "end": 3263
                      },
                      "start": 3252,
                      "end": 3263
                    },
                    "start": 3250,
                    "end": 3263
                  },
                  "start": 3248,
                  "end": 3263
                },
                "init": null,
                "definite": false,
                "start": 3248,
                "end": 3263
              }
            ],
            "declare": true,
            "start": 3234,
            "end": 3264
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 3289,
                          "end": 3291
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSBooleanKeyword",
                              "start": 3292,
                              "end": 3299
                            }
                          ],
                          "start": 3291,
                          "end": 3300
                        },
                        "start": 3289,
                        "end": 3300
                      },
                      "start": 3287,
                      "end": 3300
                    },
                    "start": 3282,
                    "end": 3300
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3303,
                    "end": 3305
                  },
                  "definite": false,
                  "start": 3282,
                  "end": 3305
                }
              ],
              "declare": false,
              "start": 3276,
              "end": 3306
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 3269,
            "end": 3306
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3324,
                    "end": 3325
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3328,
                      "end": 3332
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3335,
                      "end": 3337
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3340,
                      "end": 3342
                    },
                    "start": 3328,
                    "end": 3342
                  },
                  "definite": false,
                  "start": 3324,
                  "end": 3342
                }
              ],
              "declare": false,
              "start": 3318,
              "end": 3343
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 3311,
            "end": 3343
          }
        ],
        "start": 2919,
        "end": 3345
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 2898,
      "end": 3345
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "TypeAliases",
        "optional": false,
        "typeAnnotation": null,
        "start": 3357,
        "end": 3368
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSTypeAliasDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G0",
              "optional": false,
              "typeAnnotation": null,
              "start": 3380,
              "end": 3382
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
                    "start": 3383,
                    "end": 3384
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3383,
                  "end": 3384
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "U",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3386,
                    "end": 3387
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3386,
                  "end": 3387
                }
              ],
              "start": 3382,
              "end": 3388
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
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3393,
                    "end": 3397
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSFunctionType",
                      "typeParameters": null,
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
                                "name": "G1",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 3403,
                                "end": 3405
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
                                      "start": 3406,
                                      "end": 3407
                                    },
                                    "typeArguments": null,
                                    "start": 3406,
                                    "end": 3407
                                  }
                                ],
                                "start": 3405,
                                "end": 3408
                              },
                              "start": 3403,
                              "end": 3408
                            },
                            "start": 3401,
                            "end": 3408
                          },
                          "start": 3400,
                          "end": 3408
                        }
                      ],
                      "returnType": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSVoidKeyword",
                          "start": 3413,
                          "end": 3417
                        },
                        "start": 3410,
                        "end": 3417
                      },
                      "start": 3399,
                      "end": 3417
                    },
                    "start": 3397,
                    "end": 3417
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 3393,
                  "end": 3418
                },
                {
                  "type": "TSPropertySignature",
                  "computed": false,
                  "optional": false,
                  "readonly": true,
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "value",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3428,
                    "end": 3433
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "U",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3435,
                        "end": 3436
                      },
                      "typeArguments": null,
                      "start": 3435,
                      "end": 3436
                    },
                    "start": 3433,
                    "end": 3436
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 3419,
                  "end": 3437
                }
              ],
              "start": 3391,
              "end": 3439
            },
            "declare": false,
            "start": 3375,
            "end": 3440
          },
          {
            "type": "TSTypeAliasDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "G1",
              "optional": false,
              "typeAnnotation": null,
              "start": 3450,
              "end": 3452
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
                    "start": 3453,
                    "end": 3454
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 3453,
                  "end": 3454
                }
              ],
              "start": 3452,
              "end": 3455
            },
            "typeAnnotation": {
              "type": "TSTypeLiteral",
              "members": [
                {
                  "type": "TSMethodSignature",
                  "key": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "next",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3460,
                    "end": 3464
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
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3468,
                        "end": 3470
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
                                  "start": 3471,
                                  "end": 3472
                                },
                                "typeArguments": null,
                                "start": 3471,
                                "end": 3472
                              },
                              {
                                "type": "TSNullKeyword",
                                "start": 3475,
                                "end": 3479
                              }
                            ],
                            "start": 3471,
                            "end": 3479
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "T",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 3481,
                              "end": 3482
                            },
                            "typeArguments": null,
                            "start": 3481,
                            "end": 3482
                          }
                        ],
                        "start": 3470,
                        "end": 3483
                      },
                      "start": 3468,
                      "end": 3483
                    },
                    "start": 3466,
                    "end": 3483
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 3460,
                  "end": 3484
                }
              ],
              "start": 3458,
              "end": 3486
            },
            "declare": false,
            "start": 3445,
            "end": 3487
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
                  "name": "x0",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G0",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3511,
                        "end": 3513
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 3514,
                            "end": 3520
                          },
                          {
                            "type": "TSStringKeyword",
                            "start": 3522,
                            "end": 3528
                          }
                        ],
                        "start": 3513,
                        "end": 3529
                      },
                      "start": 3511,
                      "end": 3529
                    },
                    "start": 3509,
                    "end": 3529
                  },
                  "start": 3507,
                  "end": 3529
                },
                "init": null,
                "definite": false,
                "start": 3507,
                "end": 3529
              }
            ],
            "declare": true,
            "start": 3493,
            "end": 3530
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
                    "name": "trigger",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G0",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 3557,
                          "end": 3559
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSStringKeyword",
                              "start": 3560,
                              "end": 3566
                            },
                            {
                              "type": "TSUnionType",
                              "types": [
                                {
                                  "type": "TSStringKeyword",
                                  "start": 3568,
                                  "end": 3574
                                },
                                {
                                  "type": "TSBooleanKeyword",
                                  "start": 3577,
                                  "end": 3584
                                }
                              ],
                              "start": 3568,
                              "end": 3584
                            }
                          ],
                          "start": 3559,
                          "end": 3585
                        },
                        "start": 3557,
                        "end": 3585
                      },
                      "start": 3555,
                      "end": 3585
                    },
                    "start": 3548,
                    "end": 3585
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x0",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3588,
                    "end": 3590
                  },
                  "definite": false,
                  "start": 3548,
                  "end": 3590
                }
              ],
              "declare": false,
              "start": 3542,
              "end": 3591
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 3535,
            "end": 3591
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
                  "name": "cond",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 3617,
                      "end": 3624
                    },
                    "start": 3615,
                    "end": 3624
                  },
                  "start": 3611,
                  "end": 3624
                },
                "init": null,
                "definite": false,
                "start": 3611,
                "end": 3624
              }
            ],
            "declare": true,
            "start": 3597,
            "end": 3625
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
                  "name": "x1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3648,
                        "end": 3650
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSNumberKeyword",
                            "start": 3651,
                            "end": 3657
                          }
                        ],
                        "start": 3650,
                        "end": 3658
                      },
                      "start": 3648,
                      "end": 3658
                    },
                    "start": 3646,
                    "end": 3658
                  },
                  "start": 3644,
                  "end": 3658
                },
                "init": null,
                "definite": false,
                "start": 3644,
                "end": 3658
              }
            ],
            "declare": true,
            "start": 3630,
            "end": 3659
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
                  "name": "y1",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "G1",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3682,
                        "end": 3684
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 3685,
                            "end": 3691
                          }
                        ],
                        "start": 3684,
                        "end": 3692
                      },
                      "start": 3682,
                      "end": 3692
                    },
                    "start": 3680,
                    "end": 3692
                  },
                  "start": 3678,
                  "end": 3692
                },
                "init": null,
                "definite": false,
                "start": 3678,
                "end": 3692
              }
            ],
            "declare": true,
            "start": 3664,
            "end": 3693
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
                    "name": "check",
                    "optional": false,
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "G1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 3718,
                          "end": 3720
                        },
                        "typeArguments": {
                          "type": "TSTypeParameterInstantiation",
                          "params": [
                            {
                              "type": "TSStringKeyword",
                              "start": 3721,
                              "end": 3727
                            }
                          ],
                          "start": 3720,
                          "end": 3728
                        },
                        "start": 3718,
                        "end": 3728
                      },
                      "start": 3716,
                      "end": 3728
                    },
                    "start": 3711,
                    "end": 3728
                  },
                  "init": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x1",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3731,
                    "end": 3733
                  },
                  "definite": false,
                  "start": 3711,
                  "end": 3733
                }
              ],
              "declare": false,
              "start": 3705,
              "end": 3734
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 3698,
            "end": 3734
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
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3752,
                    "end": 3753
                  },
                  "init": {
                    "type": "ConditionalExpression",
                    "test": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "cond",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3756,
                      "end": 3760
                    },
                    "consequent": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3763,
                      "end": 3765
                    },
                    "alternate": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "y1",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3768,
                      "end": 3770
                    },
                    "start": 3756,
                    "end": 3770
                  },
                  "definite": false,
                  "start": 3752,
                  "end": 3770
                }
              ],
              "declare": false,
              "start": 3746,
              "end": 3771
            },
            "specifiers": [],
            "source": null,
            "exportKind": "value",
            "attributes": [],
            "start": 3739,
            "end": 3771
          }
        ],
        "start": 3369,
        "end": 3773
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 3347,
      "end": 3773
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 3773
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 236,
    "end": 245
  },
  {
    "type": "Identifier",
    "value": "CovariantProperty",
    "start": 246,
    "end": 263
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 264,
    "end": 265
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 270,
    "end": 279
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 280,
    "end": 282
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 282,
    "end": 283
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 283,
    "end": 284
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 284,
    "end": 285
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 286,
    "end": 287
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 287,
    "end": 288
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 289,
    "end": 290
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 291,
    "end": 295
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 295,
    "end": 296
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 296,
    "end": 297
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 297,
    "end": 298
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 299,
    "end": 301
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 301,
    "end": 302
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 302,
    "end": 303
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 303,
    "end": 304
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 304,
    "end": 305
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 306,
    "end": 311
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 311,
    "end": 312
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 313,
    "end": 314
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 314,
    "end": 315
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 316,
    "end": 317
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 322,
    "end": 331
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 332,
    "end": 334
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 334,
    "end": 335
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 335,
    "end": 336
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 336,
    "end": 337
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 338,
    "end": 339
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 340,
    "end": 344
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 344,
    "end": 345
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 346,
    "end": 348
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 348,
    "end": 349
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 349,
    "end": 350
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 350,
    "end": 351
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 352,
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
    "value": ";",
    "start": 354,
    "end": 355
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 356,
    "end": 357
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 363,
    "end": 370
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 371,
    "end": 376
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 377,
    "end": 379
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 379,
    "end": 380
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 381,
    "end": 383
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 383,
    "end": 384
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 384,
    "end": 390
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 390,
    "end": 391
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 392,
    "end": 398
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 398,
    "end": 399
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 399,
    "end": 400
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 405,
    "end": 411
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 412,
    "end": 417
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 418,
    "end": 425
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 425,
    "end": 426
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 427,
    "end": 429
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 429,
    "end": 430
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 430,
    "end": 436
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 436,
    "end": 437
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 438,
    "end": 444
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 445,
    "end": 446
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 447,
    "end": 454
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 454,
    "end": 455
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 456,
    "end": 457
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 458,
    "end": 460
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 460,
    "end": 461
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 467,
    "end": 474
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 475,
    "end": 480
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 481,
    "end": 485
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 485,
    "end": 486
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 487,
    "end": 494
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 494,
    "end": 495
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 500,
    "end": 507
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 508,
    "end": 513
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 514,
    "end": 516
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 516,
    "end": 517
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 518,
    "end": 520
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 520,
    "end": 521
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 521,
    "end": 527
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 528,
    "end": 529
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 530,
    "end": 536
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 536,
    "end": 537
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 537,
    "end": 538
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 543,
    "end": 550
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 551,
    "end": 556
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 557,
    "end": 559
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 559,
    "end": 560
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 561,
    "end": 563
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 563,
    "end": 564
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 564,
    "end": 570
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 570,
    "end": 571
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 571,
    "end": 572
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 577,
    "end": 583
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 584,
    "end": 589
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 590,
    "end": 595
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 595,
    "end": 596
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 597,
    "end": 599
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 599,
    "end": 600
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 600,
    "end": 606
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 606,
    "end": 607
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 608,
    "end": 609
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 610,
    "end": 612
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 612,
    "end": 613
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 618,
    "end": 624
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 625,
    "end": 630
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 631,
    "end": 632
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 633,
    "end": 634
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 635,
    "end": 639
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 640,
    "end": 641
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 642,
    "end": 644
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 645,
    "end": 646
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 647,
    "end": 649
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 649,
    "end": 650
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 651,
    "end": 652
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 654,
    "end": 663
  },
  {
    "type": "Identifier",
    "value": "ContravariantFunction",
    "start": 664,
    "end": 685
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 686,
    "end": 687
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 692,
    "end": 701
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 702,
    "end": 704
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 704,
    "end": 705
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 705,
    "end": 706
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 706,
    "end": 707
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 708,
    "end": 709
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 709,
    "end": 710
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 711,
    "end": 712
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 713,
    "end": 717
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 717,
    "end": 718
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 718,
    "end": 719
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 719,
    "end": 720
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 721,
    "end": 723
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 723,
    "end": 724
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 724,
    "end": 725
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 725,
    "end": 726
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 726,
    "end": 727
  },
  {
    "type": "Identifier",
    "value": "accept",
    "start": 728,
    "end": 734
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 734,
    "end": 735
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 736,
    "end": 737
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 737,
    "end": 738
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 738,
    "end": 739
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 740,
    "end": 741
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 741,
    "end": 742
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 743,
    "end": 745
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 746,
    "end": 750
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 750,
    "end": 751
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 752,
    "end": 753
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 758,
    "end": 767
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 768,
    "end": 770
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 770,
    "end": 771
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 771,
    "end": 772
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 772,
    "end": 773
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 774,
    "end": 775
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 776,
    "end": 780
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 780,
    "end": 781
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 781,
    "end": 782
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 782,
    "end": 783
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 784,
    "end": 786
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 786,
    "end": 787
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 787,
    "end": 788
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 788,
    "end": 789
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 790,
    "end": 791
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 791,
    "end": 792
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 792,
    "end": 793
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 794,
    "end": 795
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 801,
    "end": 808
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 809,
    "end": 814
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 815,
    "end": 817
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 817,
    "end": 818
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 819,
    "end": 821
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 821,
    "end": 822
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 822,
    "end": 827
  },
  {
    "type": "Punctuator",
    "value": ",",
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
    "value": "|",
    "start": 836,
    "end": 837
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 838,
    "end": 845
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 845,
    "end": 846
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 846,
    "end": 847
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 852,
    "end": 858
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 859,
    "end": 864
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 865,
    "end": 872
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 872,
    "end": 873
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 874,
    "end": 876
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 876,
    "end": 877
  },
  {
    "type": "Identifier",
    "value": "never",
    "start": 877,
    "end": 882
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 882,
    "end": 883
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 884,
    "end": 890
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 890,
    "end": 891
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 892,
    "end": 893
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 894,
    "end": 896
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 896,
    "end": 897
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 903,
    "end": 910
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 911,
    "end": 916
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 917,
    "end": 921
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 921,
    "end": 922
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 923,
    "end": 930
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 930,
    "end": 931
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 936,
    "end": 943
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 944,
    "end": 949
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 950,
    "end": 952
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 952,
    "end": 953
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 954,
    "end": 956
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 956,
    "end": 957
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 957,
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
    "value": ";",
    "start": 964,
    "end": 965
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 970,
    "end": 977
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 978,
    "end": 983
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 984,
    "end": 986
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 986,
    "end": 987
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 988,
    "end": 990
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 990,
    "end": 991
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 991,
    "end": 997
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 998,
    "end": 999
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1000,
    "end": 1006
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1006,
    "end": 1007
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1007,
    "end": 1008
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1013,
    "end": 1019
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1020,
    "end": 1025
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 1026,
    "end": 1031
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1031,
    "end": 1032
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1033,
    "end": 1035
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1035,
    "end": 1036
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1036,
    "end": 1042
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1043,
    "end": 1044
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1045,
    "end": 1051
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1051,
    "end": 1052
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1053,
    "end": 1054
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1055,
    "end": 1057
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1057,
    "end": 1058
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1063,
    "end": 1069
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1070,
    "end": 1075
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 1076,
    "end": 1077
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1078,
    "end": 1079
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 1080,
    "end": 1084
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1085,
    "end": 1086
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1087,
    "end": 1089
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1090,
    "end": 1091
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 1092,
    "end": 1094
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1094,
    "end": 1095
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1096,
    "end": 1097
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 1099,
    "end": 1108
  },
  {
    "type": "Identifier",
    "value": "CallbackMethod",
    "start": 1109,
    "end": 1123
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1124,
    "end": 1125
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1130,
    "end": 1139
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 1140,
    "end": 1142
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1142,
    "end": 1143
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1143,
    "end": 1144
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1144,
    "end": 1145
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 1146,
    "end": 1147
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1147,
    "end": 1148
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1149,
    "end": 1150
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 1151,
    "end": 1155
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1155,
    "end": 1156
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1156,
    "end": 1157
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1157,
    "end": 1158
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1159,
    "end": 1161
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1161,
    "end": 1162
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1162,
    "end": 1163
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1163,
    "end": 1164
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1164,
    "end": 1165
  },
  {
    "type": "Identifier",
    "value": "on",
    "start": 1166,
    "end": 1168
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1168,
    "end": 1169
  },
  {
    "type": "Identifier",
    "value": "fn",
    "start": 1169,
    "end": 1171
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1171,
    "end": 1172
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1173,
    "end": 1174
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1174,
    "end": 1175
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1175,
    "end": 1176
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1177,
    "end": 1178
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1178,
    "end": 1179
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 1180,
    "end": 1182
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 1183,
    "end": 1187
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1187,
    "end": 1188
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1188,
    "end": 1189
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 1190,
    "end": 1194
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1194,
    "end": 1195
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1196,
    "end": 1197
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1202,
    "end": 1211
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1212,
    "end": 1214
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1214,
    "end": 1215
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1215,
    "end": 1216
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1216,
    "end": 1217
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1218,
    "end": 1219
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 1220,
    "end": 1224
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1224,
    "end": 1225
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 1226,
    "end": 1228
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1228,
    "end": 1229
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1229,
    "end": 1230
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1230,
    "end": 1231
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1232,
    "end": 1233
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1233,
    "end": 1234
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1234,
    "end": 1235
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1236,
    "end": 1237
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1243,
    "end": 1250
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1251,
    "end": 1256
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 1257,
    "end": 1259
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1259,
    "end": 1260
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 1261,
    "end": 1263
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1263,
    "end": 1264
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1264,
    "end": 1270
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1270,
    "end": 1271
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1272,
    "end": 1278
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1278,
    "end": 1279
  },
  {
    "type": "Punctuator",
    "value": ";",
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
    "value": "const",
    "start": 1292,
    "end": 1297
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 1298,
    "end": 1305
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1305,
    "end": 1306
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 1307,
    "end": 1309
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1309,
    "end": 1310
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1310,
    "end": 1316
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1316,
    "end": 1317
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1318,
    "end": 1324
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1325,
    "end": 1326
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1327,
    "end": 1334
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1334,
    "end": 1335
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1336,
    "end": 1337
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 1338,
    "end": 1340
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1340,
    "end": 1341
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1347,
    "end": 1354
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1355,
    "end": 1360
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 1361,
    "end": 1365
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1365,
    "end": 1366
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1367,
    "end": 1374
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1374,
    "end": 1375
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1380,
    "end": 1387
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1388,
    "end": 1393
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1394,
    "end": 1396
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1396,
    "end": 1397
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1398,
    "end": 1400
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1400,
    "end": 1401
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1401,
    "end": 1407
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1407,
    "end": 1408
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1408,
    "end": 1409
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1414,
    "end": 1421
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1422,
    "end": 1427
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 1428,
    "end": 1430
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1430,
    "end": 1431
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1432,
    "end": 1434
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1434,
    "end": 1435
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1435,
    "end": 1441
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1441,
    "end": 1442
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1442,
    "end": 1443
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1448,
    "end": 1454
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1455,
    "end": 1460
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 1461,
    "end": 1466
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1466,
    "end": 1467
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1468,
    "end": 1470
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1470,
    "end": 1471
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1471,
    "end": 1477
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1477,
    "end": 1478
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1479,
    "end": 1480
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1481,
    "end": 1483
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1483,
    "end": 1484
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1489,
    "end": 1495
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1496,
    "end": 1501
  },
  {
    "type": "Identifier",
    "value": "u",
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
    "type": "Identifier",
    "value": "cond",
    "start": 1506,
    "end": 1510
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1511,
    "end": 1512
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1513,
    "end": 1515
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1516,
    "end": 1517
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 1518,
    "end": 1520
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1520,
    "end": 1521
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1522,
    "end": 1523
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 1525,
    "end": 1534
  },
  {
    "type": "Identifier",
    "value": "ExplicitIn",
    "start": 1535,
    "end": 1545
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1546,
    "end": 1547
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1552,
    "end": 1561
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 1562,
    "end": 1564
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1564,
    "end": 1565
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1565,
    "end": 1566
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1566,
    "end": 1567
  },
  {
    "type": "Keyword",
    "value": "in",
    "start": 1568,
    "end": 1570
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 1571,
    "end": 1572
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1572,
    "end": 1573
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1574,
    "end": 1575
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 1576,
    "end": 1580
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1580,
    "end": 1581
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1581,
    "end": 1582
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1582,
    "end": 1583
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1584,
    "end": 1586
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1586,
    "end": 1587
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1587,
    "end": 1588
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1588,
    "end": 1589
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1589,
    "end": 1590
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1591,
    "end": 1596
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1596,
    "end": 1597
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1597,
    "end": 1598
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1598,
    "end": 1599
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 1600,
    "end": 1601
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1601,
    "end": 1602
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1602,
    "end": 1603
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 1604,
    "end": 1608
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1608,
    "end": 1609
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1610,
    "end": 1611
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1616,
    "end": 1625
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1626,
    "end": 1628
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1628,
    "end": 1629
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1629,
    "end": 1630
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1630,
    "end": 1631
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1632,
    "end": 1633
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 1634,
    "end": 1638
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1638,
    "end": 1639
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1639,
    "end": 1640
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1640,
    "end": 1641
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 1642,
    "end": 1644
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1644,
    "end": 1645
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1645,
    "end": 1646
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1646,
    "end": 1647
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1648,
    "end": 1649
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1649,
    "end": 1650
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1650,
    "end": 1651
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1652,
    "end": 1653
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1659,
    "end": 1666
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1667,
    "end": 1672
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 1673,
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
    "value": "G0",
    "start": 1677,
    "end": 1679
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1679,
    "end": 1680
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1680,
    "end": 1686
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1686,
    "end": 1687
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1688,
    "end": 1694
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1695,
    "end": 1696
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1697,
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
    "value": ";",
    "start": 1705,
    "end": 1706
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1711,
    "end": 1717
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1718,
    "end": 1723
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 1724,
    "end": 1731
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1731,
    "end": 1732
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 1733,
    "end": 1735
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1735,
    "end": 1736
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1736,
    "end": 1742
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1742,
    "end": 1743
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1744,
    "end": 1750
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1750,
    "end": 1751
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1752,
    "end": 1753
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 1754,
    "end": 1756
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1756,
    "end": 1757
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1763,
    "end": 1770
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1771,
    "end": 1776
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 1777,
    "end": 1781
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1781,
    "end": 1782
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1783,
    "end": 1790
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1790,
    "end": 1791
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1796,
    "end": 1803
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1804,
    "end": 1809
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1810,
    "end": 1812
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1812,
    "end": 1813
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1814,
    "end": 1816
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1816,
    "end": 1817
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1817,
    "end": 1823
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1823,
    "end": 1824
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1824,
    "end": 1825
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1830,
    "end": 1837
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1838,
    "end": 1843
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 1844,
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
    "value": "G1",
    "start": 1848,
    "end": 1850
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1850,
    "end": 1851
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1851,
    "end": 1857
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1858,
    "end": 1859
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1860,
    "end": 1866
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1866,
    "end": 1867
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1867,
    "end": 1868
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1873,
    "end": 1879
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1880,
    "end": 1885
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 1886,
    "end": 1891
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1891,
    "end": 1892
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 1893,
    "end": 1895
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1895,
    "end": 1896
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1896,
    "end": 1902
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1903,
    "end": 1904
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1905,
    "end": 1911
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1911,
    "end": 1912
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1913,
    "end": 1914
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1915,
    "end": 1917
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1917,
    "end": 1918
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 1923,
    "end": 1929
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1930,
    "end": 1935
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 1936,
    "end": 1937
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1938,
    "end": 1939
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 1940,
    "end": 1944
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1945,
    "end": 1946
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 1947,
    "end": 1949
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1950,
    "end": 1951
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 1952,
    "end": 1954
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1954,
    "end": 1955
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1956,
    "end": 1957
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 1959,
    "end": 1968
  },
  {
    "type": "Identifier",
    "value": "SwappedSelfReference",
    "start": 1969,
    "end": 1989
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1990,
    "end": 1991
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1996,
    "end": 2005
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2006,
    "end": 2008
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2008,
    "end": 2009
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2009,
    "end": 2010
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2010,
    "end": 2011
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2012,
    "end": 2013
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 2014,
    "end": 2018
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2018,
    "end": 2019
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2019,
    "end": 2020
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2020,
    "end": 2021
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2022,
    "end": 2024
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2024,
    "end": 2025
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2025,
    "end": 2026
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2027,
    "end": 2028
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2029,
    "end": 2033
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2033,
    "end": 2034
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2035,
    "end": 2036
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2036,
    "end": 2037
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2037,
    "end": 2038
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 2039,
    "end": 2047
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 2048,
    "end": 2053
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2053,
    "end": 2054
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2055,
    "end": 2056
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2056,
    "end": 2057
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2058,
    "end": 2059
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 2064,
    "end": 2073
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2074,
    "end": 2076
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2076,
    "end": 2077
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2077,
    "end": 2078
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2078,
    "end": 2079
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2080,
    "end": 2081
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2081,
    "end": 2082
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2083,
    "end": 2084
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 2085,
    "end": 2093
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 2094,
    "end": 2098
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2098,
    "end": 2099
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2100,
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
    "value": "U",
    "start": 2103,
    "end": 2104
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2105,
    "end": 2106
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2107,
    "end": 2111
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2111,
    "end": 2112
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2112,
    "end": 2113
  },
  {
    "type": "Identifier",
    "value": "extra",
    "start": 2114,
    "end": 2119
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2119,
    "end": 2120
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2120,
    "end": 2121
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2121,
    "end": 2122
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2123,
    "end": 2125
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2125,
    "end": 2126
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2126,
    "end": 2127
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2127,
    "end": 2128
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2129,
    "end": 2130
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2130,
    "end": 2131
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2131,
    "end": 2132
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2132,
    "end": 2133
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 2134,
    "end": 2138
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2138,
    "end": 2139
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2140,
    "end": 2141
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2147,
    "end": 2154
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2155,
    "end": 2160
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 2161,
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
    "value": "G0",
    "start": 2165,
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
    "value": "string",
    "start": 2168,
    "end": 2174
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2174,
    "end": 2175
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2175,
    "end": 2176
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 2181,
    "end": 2187
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2188,
    "end": 2193
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 2194,
    "end": 2201
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2201,
    "end": 2202
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2203,
    "end": 2205
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2205,
    "end": 2206
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2206,
    "end": 2212
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2213,
    "end": 2214
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2215,
    "end": 2222
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2222,
    "end": 2223
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2224,
    "end": 2225
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 2226,
    "end": 2228
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2228,
    "end": 2229
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2235,
    "end": 2242
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2243,
    "end": 2248
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 2249,
    "end": 2253
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2253,
    "end": 2254
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2255,
    "end": 2262
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2262,
    "end": 2263
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2268,
    "end": 2275
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2276,
    "end": 2281
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 2282,
    "end": 2284
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2284,
    "end": 2285
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2286,
    "end": 2288
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2288,
    "end": 2289
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2289,
    "end": 2295
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2296,
    "end": 2297
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2298,
    "end": 2304
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2304,
    "end": 2305
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2306,
    "end": 2312
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2313,
    "end": 2314
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2315,
    "end": 2321
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2321,
    "end": 2322
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2322,
    "end": 2323
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2328,
    "end": 2335
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2336,
    "end": 2341
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 2342,
    "end": 2344
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2344,
    "end": 2345
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2346,
    "end": 2348
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2348,
    "end": 2349
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2349,
    "end": 2355
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2356,
    "end": 2357
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2358,
    "end": 2364
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2364,
    "end": 2365
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2366,
    "end": 2372
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2372,
    "end": 2373
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2373,
    "end": 2374
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 2379,
    "end": 2385
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2386,
    "end": 2391
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 2392,
    "end": 2397
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2397,
    "end": 2398
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2399,
    "end": 2401
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2401,
    "end": 2402
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2402,
    "end": 2408
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2409,
    "end": 2410
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2411,
    "end": 2417
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2417,
    "end": 2418
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2419,
    "end": 2425
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2425,
    "end": 2426
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2427,
    "end": 2428
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 2429,
    "end": 2431
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2431,
    "end": 2432
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 2437,
    "end": 2443
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2444,
    "end": 2449
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 2450,
    "end": 2451
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2452,
    "end": 2453
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 2454,
    "end": 2458
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 2459,
    "end": 2460
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 2461,
    "end": 2463
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2464,
    "end": 2465
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 2466,
    "end": 2468
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2468,
    "end": 2469
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2470,
    "end": 2471
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 2473,
    "end": 2482
  },
  {
    "type": "Identifier",
    "value": "UnionProperty",
    "start": 2483,
    "end": 2496
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2497,
    "end": 2498
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2503,
    "end": 2507
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2508,
    "end": 2510
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2510,
    "end": 2511
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2511,
    "end": 2512
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2512,
    "end": 2513
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2514,
    "end": 2515
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2515,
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
    "value": "next",
    "start": 2521,
    "end": 2525
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2525,
    "end": 2526
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2526,
    "end": 2527
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2527,
    "end": 2528
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2529,
    "end": 2531
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2531,
    "end": 2532
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2532,
    "end": 2533
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2533,
    "end": 2534
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2534,
    "end": 2535
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 2536,
    "end": 2541
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2541,
    "end": 2542
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2543,
    "end": 2544
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2545,
    "end": 2546
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 2547,
    "end": 2548
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2548,
    "end": 2549
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2550,
    "end": 2551
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2551,
    "end": 2552
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 2557,
    "end": 2566
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2567,
    "end": 2569
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2569,
    "end": 2570
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2570,
    "end": 2571
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2571,
    "end": 2572
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2573,
    "end": 2574
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 2575,
    "end": 2579
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2579,
    "end": 2580
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2581,
    "end": 2583
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2583,
    "end": 2584
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2584,
    "end": 2585
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2585,
    "end": 2586
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2587,
    "end": 2588
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2589,
    "end": 2590
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2591,
    "end": 2595
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2595,
    "end": 2596
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2596,
    "end": 2597
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2598,
    "end": 2599
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2605,
    "end": 2612
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2613,
    "end": 2618
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 2619,
    "end": 2621
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2621,
    "end": 2622
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2623,
    "end": 2625
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2625,
    "end": 2626
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2626,
    "end": 2632
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2632,
    "end": 2633
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2634,
    "end": 2641
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2641,
    "end": 2642
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2642,
    "end": 2643
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 2648,
    "end": 2654
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2655,
    "end": 2660
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 2661,
    "end": 2668
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2668,
    "end": 2669
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2670,
    "end": 2672
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2672,
    "end": 2673
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2673,
    "end": 2679
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2680,
    "end": 2681
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2682,
    "end": 2689
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2689,
    "end": 2690
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2691,
    "end": 2698
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2698,
    "end": 2699
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2700,
    "end": 2701
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 2702,
    "end": 2704
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2704,
    "end": 2705
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2711,
    "end": 2718
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2719,
    "end": 2724
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 2725,
    "end": 2729
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2729,
    "end": 2730
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2731,
    "end": 2738
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2738,
    "end": 2739
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2744,
    "end": 2751
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2752,
    "end": 2757
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 2758,
    "end": 2760
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2760,
    "end": 2761
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2762,
    "end": 2764
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2764,
    "end": 2765
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2765,
    "end": 2771
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2772,
    "end": 2773
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2774,
    "end": 2780
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2780,
    "end": 2781
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2781,
    "end": 2782
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2787,
    "end": 2794
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2795,
    "end": 2800
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 2801,
    "end": 2803
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2803,
    "end": 2804
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2805,
    "end": 2807
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2807,
    "end": 2808
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2808,
    "end": 2814
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2814,
    "end": 2815
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2815,
    "end": 2816
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 2821,
    "end": 2827
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2828,
    "end": 2833
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 2834,
    "end": 2839
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2839,
    "end": 2840
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2841,
    "end": 2843
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2843,
    "end": 2844
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2844,
    "end": 2850
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2850,
    "end": 2851
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2852,
    "end": 2853
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 2854,
    "end": 2856
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2856,
    "end": 2857
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 2862,
    "end": 2868
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2869,
    "end": 2874
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 2875,
    "end": 2876
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2877,
    "end": 2878
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 2879,
    "end": 2883
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 2884,
    "end": 2885
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 2886,
    "end": 2888
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2889,
    "end": 2890
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 2891,
    "end": 2893
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2893,
    "end": 2894
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2895,
    "end": 2896
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 2898,
    "end": 2907
  },
  {
    "type": "Identifier",
    "value": "ThreeTypes",
    "start": 2908,
    "end": 2918
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2919,
    "end": 2920
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 2925,
    "end": 2934
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 2935,
    "end": 2937
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2937,
    "end": 2938
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2938,
    "end": 2939
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2939,
    "end": 2940
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2941,
    "end": 2942
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 2943,
    "end": 2947
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2947,
    "end": 2948
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2948,
    "end": 2949
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2949,
    "end": 2950
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2951,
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
    "value": "T",
    "start": 2954,
    "end": 2955
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2955,
    "end": 2956
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2956,
    "end": 2957
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 2958,
    "end": 2963
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2963,
    "end": 2964
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2964,
    "end": 2965
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2965,
    "end": 2966
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2967,
    "end": 2968
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2968,
    "end": 2969
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2970,
    "end": 2971
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 2976,
    "end": 2980
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 2981,
    "end": 2983
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2983,
    "end": 2984
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2984,
    "end": 2985
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2985,
    "end": 2986
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2987,
    "end": 2988
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2989,
    "end": 2990
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 2991,
    "end": 2995
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2995,
    "end": 2996
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2996,
    "end": 2997
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2997,
    "end": 2998
  },
  {
    "type": "Identifier",
    "value": "G2",
    "start": 2999,
    "end": 3001
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3001,
    "end": 3002
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3002,
    "end": 3003
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3003,
    "end": 3004
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3004,
    "end": 3005
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3006,
    "end": 3007
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3007,
    "end": 3008
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3013,
    "end": 3017
  },
  {
    "type": "Identifier",
    "value": "G2",
    "start": 3018,
    "end": 3020
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3020,
    "end": 3021
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3021,
    "end": 3022
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3022,
    "end": 3023
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3024,
    "end": 3025
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3026,
    "end": 3027
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 3028,
    "end": 3032
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3032,
    "end": 3033
  },
  {
    "type": "Identifier",
    "value": "fn",
    "start": 3033,
    "end": 3035
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3035,
    "end": 3036
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3037,
    "end": 3038
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3038,
    "end": 3039
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3039,
    "end": 3040
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 3041,
    "end": 3043
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3043,
    "end": 3044
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3044,
    "end": 3045
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3046,
    "end": 3047
  },
  {
    "type": "Null",
    "value": "null",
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
    "value": ")",
    "start": 3053,
    "end": 3054
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 3055,
    "end": 3057
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 3058,
    "end": 3062
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3062,
    "end": 3063
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3063,
    "end": 3064
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 3065,
    "end": 3069
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3069,
    "end": 3070
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3071,
    "end": 3072
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3072,
    "end": 3073
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3079,
    "end": 3086
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3087,
    "end": 3092
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 3093,
    "end": 3095
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3095,
    "end": 3096
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 3097,
    "end": 3099
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3099,
    "end": 3100
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3100,
    "end": 3106
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3106,
    "end": 3107
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3107,
    "end": 3108
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 3113,
    "end": 3119
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3120,
    "end": 3125
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 3126,
    "end": 3133
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3133,
    "end": 3134
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 3135,
    "end": 3137
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3137,
    "end": 3138
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3138,
    "end": 3144
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3145,
    "end": 3146
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 3147,
    "end": 3154
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3154,
    "end": 3155
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3156,
    "end": 3157
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 3158,
    "end": 3160
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3160,
    "end": 3161
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3167,
    "end": 3174
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3175,
    "end": 3180
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 3181,
    "end": 3185
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3185,
    "end": 3186
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 3187,
    "end": 3194
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3194,
    "end": 3195
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3200,
    "end": 3207
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3208,
    "end": 3213
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 3214,
    "end": 3216
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3216,
    "end": 3217
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3218,
    "end": 3220
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3220,
    "end": 3221
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3221,
    "end": 3227
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3227,
    "end": 3228
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3228,
    "end": 3229
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3234,
    "end": 3241
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3242,
    "end": 3247
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 3248,
    "end": 3250
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3250,
    "end": 3251
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3252,
    "end": 3254
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3254,
    "end": 3255
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 3255,
    "end": 3262
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3262,
    "end": 3263
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3263,
    "end": 3264
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 3269,
    "end": 3275
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3276,
    "end": 3281
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 3282,
    "end": 3287
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3287,
    "end": 3288
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3289,
    "end": 3291
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3291,
    "end": 3292
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 3292,
    "end": 3299
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3299,
    "end": 3300
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3301,
    "end": 3302
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 3303,
    "end": 3305
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3305,
    "end": 3306
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 3311,
    "end": 3317
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3318,
    "end": 3323
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3324,
    "end": 3325
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3326,
    "end": 3327
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 3328,
    "end": 3332
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3333,
    "end": 3334
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 3335,
    "end": 3337
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3338,
    "end": 3339
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 3340,
    "end": 3342
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3342,
    "end": 3343
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3344,
    "end": 3345
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 3347,
    "end": 3356
  },
  {
    "type": "Identifier",
    "value": "TypeAliases",
    "start": 3357,
    "end": 3368
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3369,
    "end": 3370
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3375,
    "end": 3379
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 3380,
    "end": 3382
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3382,
    "end": 3383
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3383,
    "end": 3384
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3384,
    "end": 3385
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3386,
    "end": 3387
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3387,
    "end": 3388
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3389,
    "end": 3390
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3391,
    "end": 3392
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 3393,
    "end": 3397
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3397,
    "end": 3398
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3399,
    "end": 3400
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3400,
    "end": 3401
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3401,
    "end": 3402
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3403,
    "end": 3405
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3405,
    "end": 3406
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3406,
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
    "value": ")",
    "start": 3408,
    "end": 3409
  },
  {
    "type": "Punctuator",
    "value": "=>",
    "start": 3410,
    "end": 3412
  },
  {
    "type": "Keyword",
    "value": "void",
    "start": 3413,
    "end": 3417
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3417,
    "end": 3418
  },
  {
    "type": "Identifier",
    "value": "readonly",
    "start": 3419,
    "end": 3427
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 3428,
    "end": 3433
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3433,
    "end": 3434
  },
  {
    "type": "Identifier",
    "value": "U",
    "start": 3435,
    "end": 3436
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3436,
    "end": 3437
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3438,
    "end": 3439
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3439,
    "end": 3440
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3445,
    "end": 3449
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3450,
    "end": 3452
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3452,
    "end": 3453
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3453,
    "end": 3454
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3454,
    "end": 3455
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3456,
    "end": 3457
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3458,
    "end": 3459
  },
  {
    "type": "Identifier",
    "value": "next",
    "start": 3460,
    "end": 3464
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3464,
    "end": 3465
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3465,
    "end": 3466
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3466,
    "end": 3467
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 3468,
    "end": 3470
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3470,
    "end": 3471
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3471,
    "end": 3472
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3473,
    "end": 3474
  },
  {
    "type": "Null",
    "value": "null",
    "start": 3475,
    "end": 3479
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3479,
    "end": 3480
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3481,
    "end": 3482
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3482,
    "end": 3483
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3483,
    "end": 3484
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3485,
    "end": 3486
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3486,
    "end": 3487
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3493,
    "end": 3500
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3501,
    "end": 3506
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 3507,
    "end": 3509
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3509,
    "end": 3510
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 3511,
    "end": 3513
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3513,
    "end": 3514
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3514,
    "end": 3520
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3520,
    "end": 3521
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3522,
    "end": 3528
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3528,
    "end": 3529
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3529,
    "end": 3530
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 3535,
    "end": 3541
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3542,
    "end": 3547
  },
  {
    "type": "Identifier",
    "value": "trigger",
    "start": 3548,
    "end": 3555
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3555,
    "end": 3556
  },
  {
    "type": "Identifier",
    "value": "G0",
    "start": 3557,
    "end": 3559
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3559,
    "end": 3560
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3560,
    "end": 3566
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3566,
    "end": 3567
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3568,
    "end": 3574
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3575,
    "end": 3576
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 3577,
    "end": 3584
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3584,
    "end": 3585
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3586,
    "end": 3587
  },
  {
    "type": "Identifier",
    "value": "x0",
    "start": 3588,
    "end": 3590
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3590,
    "end": 3591
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3597,
    "end": 3604
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3605,
    "end": 3610
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 3611,
    "end": 3615
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3615,
    "end": 3616
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 3617,
    "end": 3624
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3624,
    "end": 3625
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3630,
    "end": 3637
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3638,
    "end": 3643
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 3644,
    "end": 3646
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3646,
    "end": 3647
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3648,
    "end": 3650
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3650,
    "end": 3651
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 3651,
    "end": 3657
  },
  {
    "type": "Punctuator",
    "value": ">",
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
    "value": "declare",
    "start": 3664,
    "end": 3671
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3672,
    "end": 3677
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 3678,
    "end": 3680
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3680,
    "end": 3681
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3682,
    "end": 3684
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3684,
    "end": 3685
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3685,
    "end": 3691
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3691,
    "end": 3692
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3692,
    "end": 3693
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 3698,
    "end": 3704
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3705,
    "end": 3710
  },
  {
    "type": "Identifier",
    "value": "check",
    "start": 3711,
    "end": 3716
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3716,
    "end": 3717
  },
  {
    "type": "Identifier",
    "value": "G1",
    "start": 3718,
    "end": 3720
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3720,
    "end": 3721
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3721,
    "end": 3727
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3727,
    "end": 3728
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3729,
    "end": 3730
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 3731,
    "end": 3733
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3733,
    "end": 3734
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 3739,
    "end": 3745
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3746,
    "end": 3751
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3752,
    "end": 3753
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3754,
    "end": 3755
  },
  {
    "type": "Identifier",
    "value": "cond",
    "start": 3756,
    "end": 3760
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 3761,
    "end": 3762
  },
  {
    "type": "Identifier",
    "value": "x1",
    "start": 3763,
    "end": 3765
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3766,
    "end": 3767
  },
  {
    "type": "Identifier",
    "value": "y1",
    "start": 3768,
    "end": 3770
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3770,
    "end": 3771
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3772,
    "end": 3773
  }
]
```
