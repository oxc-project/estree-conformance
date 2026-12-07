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
        "name": "returnsOuter",
        "optional": false,
        "typeAnnotation": null,
        "start": 106,
        "end": 118
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 190,
              "end": 191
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
                    "start": 192,
                    "end": 193
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 192,
                  "end": 193
                }
              ],
              "start": 191,
              "end": 194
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
                    "name": "h",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 205,
                    "end": 206
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": {
                    "type": "TSTypeParameterDeclaration",
                    "params": [
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "M",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 207,
                          "end": 208
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 207,
                        "end": 208
                      }
                    ],
                    "start": 206,
                    "end": 209
                  },
                  "params": [
                    {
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
                            "name": "M",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 213,
                            "end": 214
                          },
                          "typeArguments": null,
                          "start": 213,
                          "end": 214
                        },
                        "start": 211,
                        "end": 214
                      },
                      "start": 210,
                      "end": 214
                    },
                    {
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
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 219,
                            "end": 220
                          },
                          "typeArguments": null,
                          "start": 219,
                          "end": 220
                        },
                        "start": 217,
                        "end": 220
                      },
                      "start": 216,
                      "end": 220
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "X",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 224,
                            "end": 225
                          },
                          "typeArguments": {
                            "type": "TSTypeParameterInstantiation",
                            "params": [
                              {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "M",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 226,
                                  "end": 227
                                },
                                "typeArguments": null,
                                "start": 226,
                                "end": 227
                              }
                            ],
                            "start": 225,
                            "end": 228
                          },
                          "start": 224,
                          "end": 228
                        },
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 230,
                            "end": 231
                          },
                          "typeArguments": null,
                          "start": 230,
                          "end": 231
                        }
                      ],
                      "start": 223,
                      "end": 232
                    },
                    "start": 221,
                    "end": 232
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 205,
                  "end": 233
                }
              ],
              "start": 195,
              "end": 239
            },
            "declare": false,
            "start": 180,
            "end": 239
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Y",
              "optional": false,
              "typeAnnotation": null,
              "start": 254,
              "end": 255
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
                    "start": 256,
                    "end": 257
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 256,
                  "end": 257
                }
              ],
              "start": 255,
              "end": 258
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
                    "name": "h",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 269,
                    "end": 270
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": {
                    "type": "TSTypeParameterDeclaration",
                    "params": [
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "M",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 271,
                          "end": 272
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 271,
                        "end": 272
                      }
                    ],
                    "start": 270,
                    "end": 273
                  },
                  "params": [
                    {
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
                            "name": "M",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 277,
                            "end": 278
                          },
                          "typeArguments": null,
                          "start": 277,
                          "end": 278
                        },
                        "start": 275,
                        "end": 278
                      },
                      "start": 274,
                      "end": 278
                    },
                    {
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
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 283,
                            "end": 284
                          },
                          "typeArguments": null,
                          "start": 283,
                          "end": 284
                        },
                        "start": 281,
                        "end": 284
                      },
                      "start": 280,
                      "end": 284
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTupleType",
                      "elementTypes": [
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Y",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 288,
                            "end": 289
                          },
                          "typeArguments": {
                            "type": "TSTypeParameterInstantiation",
                            "params": [
                              {
                                "type": "TSTypeReference",
                                "typeName": {
                                  "type": "Identifier",
                                  "decorators": [],
                                  "name": "M",
                                  "optional": false,
                                  "typeAnnotation": null,
                                  "start": 290,
                                  "end": 291
                                },
                                "typeArguments": null,
                                "start": 290,
                                "end": 291
                              }
                            ],
                            "start": 289,
                            "end": 292
                          },
                          "start": 288,
                          "end": 292
                        },
                        {
                          "type": "TSUnionType",
                          "types": [
                            {
                              "type": "TSTypeReference",
                              "typeName": {
                                "type": "Identifier",
                                "decorators": [],
                                "name": "M",
                                "optional": false,
                                "typeAnnotation": null,
                                "start": 294,
                                "end": 295
                              },
                              "typeArguments": null,
                              "start": 294,
                              "end": 295
                            },
                            {
                              "type": "TSStringKeyword",
                              "start": 298,
                              "end": 304
                            }
                          ],
                          "start": 294,
                          "end": 304
                        }
                      ],
                      "start": 287,
                      "end": 305
                    },
                    "start": 285,
                    "end": 305
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 269,
                  "end": 306
                }
              ],
              "start": 259,
              "end": 312
            },
            "declare": false,
            "start": 244,
            "end": 312
          },
          {
            "type": "VariableDeclaration",
            "kind": "let",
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
                        "type": "Identifier",
                        "decorators": [],
                        "name": "X",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 332,
                        "end": 333
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 334,
                            "end": 340
                          }
                        ],
                        "start": 333,
                        "end": 341
                      },
                      "start": 332,
                      "end": 341
                    },
                    "start": 330,
                    "end": 341
                  },
                  "start": 329,
                  "end": 341
                },
                "init": null,
                "definite": false,
                "start": 329,
                "end": 341
              }
            ],
            "declare": true,
            "start": 317,
            "end": 342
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
                  "name": "y",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Y",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 356,
                        "end": 357
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSStringKeyword",
                            "start": 358,
                            "end": 364
                          }
                        ],
                        "start": 357,
                        "end": 365
                      },
                      "start": 356,
                      "end": 365
                    },
                    "start": 354,
                    "end": 365
                  },
                  "start": 353,
                  "end": 365
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 368,
                  "end": 369
                },
                "definite": false,
                "start": 353,
                "end": 369
              }
            ],
            "declare": false,
            "start": 347,
            "end": 370
          }
        ],
        "start": 119,
        "end": 381
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 96,
      "end": 381
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "sourceReturnsOuter",
        "optional": false,
        "typeAnnotation": null,
        "start": 393,
        "end": 411
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "SourceOuter",
              "optional": false,
              "typeAnnotation": null,
              "start": 516,
              "end": 527
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 528,
                    "end": 531
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 528,
                  "end": 531
                }
              ],
              "start": 527,
              "end": 532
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
                    "name": "outer",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 543,
                    "end": 548
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                          "start": 549,
                          "end": 550
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 549,
                        "end": 550
                      }
                    ],
                    "start": 548,
                    "end": 551
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 559,
                            "end": 560
                          },
                          "typeArguments": null,
                          "start": 559,
                          "end": 560
                        },
                        "start": 557,
                        "end": 560
                      },
                      "start": 552,
                      "end": 560
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 567,
                            "end": 570
                          },
                          "typeArguments": null,
                          "start": 567,
                          "end": 570
                        },
                        "start": 565,
                        "end": 570
                      },
                      "start": 562,
                      "end": 570
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "SourceInner",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 573,
                        "end": 584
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
                              "start": 585,
                              "end": 586
                            },
                            "typeArguments": null,
                            "start": 585,
                            "end": 586
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Tag",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 588,
                              "end": 591
                            },
                            "typeArguments": null,
                            "start": 588,
                            "end": 591
                          }
                        ],
                        "start": 584,
                        "end": 592
                      },
                      "start": 573,
                      "end": 592
                    },
                    "start": 571,
                    "end": 592
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 543,
                  "end": 593
                }
              ],
              "start": 533,
              "end": 599
            },
            "declare": false,
            "start": 506,
            "end": 599
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TargetOuter",
              "optional": false,
              "typeAnnotation": null,
              "start": 614,
              "end": 625
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 626,
                    "end": 629
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 626,
                  "end": 629
                }
              ],
              "start": 625,
              "end": 630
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
                    "name": "outer",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 641,
                    "end": 646
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                          "start": 647,
                          "end": 648
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 647,
                        "end": 648
                      }
                    ],
                    "start": 646,
                    "end": 649
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 657,
                            "end": 658
                          },
                          "typeArguments": null,
                          "start": 657,
                          "end": 658
                        },
                        "start": 655,
                        "end": 658
                      },
                      "start": 650,
                      "end": 658
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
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
                      "start": 660,
                      "end": 668
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TargetInner",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 671,
                        "end": 682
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
                              "start": 683,
                              "end": 684
                            },
                            "typeArguments": null,
                            "start": 683,
                            "end": 684
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Tag",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 686,
                              "end": 689
                            },
                            "typeArguments": null,
                            "start": 686,
                            "end": 689
                          }
                        ],
                        "start": 682,
                        "end": 690
                      },
                      "start": 671,
                      "end": 690
                    },
                    "start": 669,
                    "end": 690
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 641,
                  "end": 691
                }
              ],
              "start": 631,
              "end": 697
            },
            "declare": false,
            "start": 604,
            "end": 697
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "SourceInner",
              "optional": false,
              "typeAnnotation": null,
              "start": 712,
              "end": 723
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 724,
                    "end": 725
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 724,
                  "end": 725
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 727,
                    "end": 730
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 727,
                  "end": 730
                }
              ],
              "start": 723,
              "end": 731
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
                    "name": "inner",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 742,
                    "end": 747
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                          "start": 748,
                          "end": 749
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 748,
                        "end": 749
                      }
                    ],
                    "start": 747,
                    "end": 750
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 758,
                            "end": 759
                          },
                          "typeArguments": null,
                          "start": 758,
                          "end": 759
                        },
                        "start": 756,
                        "end": 759
                      },
                      "start": 751,
                      "end": 759
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 766,
                            "end": 769
                          },
                          "typeArguments": null,
                          "start": 766,
                          "end": 769
                        },
                        "start": 764,
                        "end": 769
                      },
                      "start": 761,
                      "end": 769
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "A",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 772,
                        "end": 773
                      },
                      "typeArguments": null,
                      "start": 772,
                      "end": 773
                    },
                    "start": 770,
                    "end": 773
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 742,
                  "end": 774
                }
              ],
              "start": 732,
              "end": 780
            },
            "declare": false,
            "start": 702,
            "end": 780
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TargetInner",
              "optional": false,
              "typeAnnotation": null,
              "start": 795,
              "end": 806
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 807,
                    "end": 808
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 807,
                  "end": 808
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 810,
                    "end": 813
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 810,
                  "end": 813
                }
              ],
              "start": 806,
              "end": 814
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
                    "name": "inner",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 825,
                    "end": 830
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                          "start": 831,
                          "end": 832
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 831,
                        "end": 832
                      }
                    ],
                    "start": 830,
                    "end": 833
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 841,
                            "end": 842
                          },
                          "typeArguments": null,
                          "start": 841,
                          "end": 842
                        },
                        "start": 839,
                        "end": 842
                      },
                      "start": 834,
                      "end": 842
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 849,
                            "end": 852
                          },
                          "typeArguments": null,
                          "start": 849,
                          "end": 852
                        },
                        "start": 847,
                        "end": 852
                      },
                      "start": 844,
                      "end": 852
                    }
                  ],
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
                        "start": 855,
                        "end": 856
                      },
                      "typeArguments": null,
                      "start": 855,
                      "end": 856
                    },
                    "start": 853,
                    "end": 856
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 825,
                  "end": 857
                }
              ],
              "start": 815,
              "end": 863
            },
            "declare": false,
            "start": 785,
            "end": 863
          },
          {
            "type": "VariableDeclaration",
            "kind": "let",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "source",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "SourceOuter",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 888,
                        "end": 899
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": 0,
                              "raw": "0",
                              "start": 900,
                              "end": 901
                            },
                            "start": 900,
                            "end": 901
                          }
                        ],
                        "start": 899,
                        "end": 902
                      },
                      "start": 888,
                      "end": 902
                    },
                    "start": 886,
                    "end": 902
                  },
                  "start": 880,
                  "end": 902
                },
                "init": null,
                "definite": false,
                "start": 880,
                "end": 902
              }
            ],
            "declare": true,
            "start": 868,
            "end": 903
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
                  "name": "target",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TargetOuter",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 922,
                        "end": 933
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": 0,
                              "raw": "0",
                              "start": 934,
                              "end": 935
                            },
                            "start": 934,
                            "end": 935
                          }
                        ],
                        "start": 933,
                        "end": 936
                      },
                      "start": 922,
                      "end": 936
                    },
                    "start": 920,
                    "end": 936
                  },
                  "start": 914,
                  "end": 936
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "source",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 939,
                  "end": 945
                },
                "definite": false,
                "start": 914,
                "end": 945
              }
            ],
            "declare": false,
            "start": 908,
            "end": 946
          }
        ],
        "start": 412,
        "end": 957
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 383,
      "end": 957
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "boundByOuter",
        "optional": false,
        "typeAnnotation": null,
        "start": 969,
        "end": 981
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "SourceOuter",
              "optional": false,
              "typeAnnotation": null,
              "start": 1083,
              "end": 1094
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1095,
                    "end": 1098
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1095,
                  "end": 1098
                }
              ],
              "start": 1094,
              "end": 1099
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
                    "name": "outer",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1110,
                    "end": 1115
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                          "start": 1116,
                          "end": 1117
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 1116,
                        "end": 1117
                      }
                    ],
                    "start": 1115,
                    "end": 1118
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 1126,
                            "end": 1127
                          },
                          "typeArguments": null,
                          "start": 1126,
                          "end": 1127
                        },
                        "start": 1124,
                        "end": 1127
                      },
                      "start": 1119,
                      "end": 1127
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1134,
                            "end": 1137
                          },
                          "typeArguments": null,
                          "start": 1134,
                          "end": 1137
                        },
                        "start": 1132,
                        "end": 1137
                      },
                      "start": 1129,
                      "end": 1137
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "SourceMiddle",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1140,
                        "end": 1152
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
                              "start": 1153,
                              "end": 1154
                            },
                            "typeArguments": null,
                            "start": 1153,
                            "end": 1154
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Tag",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1156,
                              "end": 1159
                            },
                            "typeArguments": null,
                            "start": 1156,
                            "end": 1159
                          }
                        ],
                        "start": 1152,
                        "end": 1160
                      },
                      "start": 1140,
                      "end": 1160
                    },
                    "start": 1138,
                    "end": 1160
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1110,
                  "end": 1161
                }
              ],
              "start": 1100,
              "end": 1167
            },
            "declare": false,
            "start": 1073,
            "end": 1167
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TargetOuter",
              "optional": false,
              "typeAnnotation": null,
              "start": 1182,
              "end": 1193
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1194,
                    "end": 1197
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1194,
                  "end": 1197
                }
              ],
              "start": 1193,
              "end": 1198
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
                    "name": "outer",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1209,
                    "end": 1214
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 1225,
                            "end": 1226
                          },
                          "typeArguments": null,
                          "start": 1225,
                          "end": 1226
                        },
                        "start": 1223,
                        "end": 1226
                      },
                      "start": 1218,
                      "end": 1226
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1233,
                            "end": 1236
                          },
                          "typeArguments": null,
                          "start": 1233,
                          "end": 1236
                        },
                        "start": 1231,
                        "end": 1236
                      },
                      "start": 1228,
                      "end": 1236
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TargetMiddle",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1239,
                        "end": 1251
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
                              "start": 1252,
                              "end": 1253
                            },
                            "typeArguments": null,
                            "start": 1252,
                            "end": 1253
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Tag",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1255,
                              "end": 1258
                            },
                            "typeArguments": null,
                            "start": 1255,
                            "end": 1258
                          }
                        ],
                        "start": 1251,
                        "end": 1259
                      },
                      "start": 1239,
                      "end": 1259
                    },
                    "start": 1237,
                    "end": 1259
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1209,
                  "end": 1260
                }
              ],
              "start": 1199,
              "end": 1266
            },
            "declare": false,
            "start": 1172,
            "end": 1266
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "SourceMiddle",
              "optional": false,
              "typeAnnotation": null,
              "start": 1281,
              "end": 1293
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1294,
                    "end": 1295
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1294,
                  "end": 1295
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1297,
                    "end": 1300
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1297,
                  "end": 1300
                }
              ],
              "start": 1293,
              "end": 1301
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
                    "name": "middle",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1312,
                    "end": 1318
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": {
                    "type": "TSTypeParameterDeclaration",
                    "params": [
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Bound",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1319,
                          "end": 1324
                        },
                        "constraint": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "A",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1333,
                            "end": 1334
                          },
                          "typeArguments": null,
                          "start": 1333,
                          "end": 1334
                        },
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 1319,
                        "end": 1334
                      }
                    ],
                    "start": 1318,
                    "end": 1335
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Bound",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1343,
                            "end": 1348
                          },
                          "typeArguments": null,
                          "start": 1343,
                          "end": 1348
                        },
                        "start": 1341,
                        "end": 1348
                      },
                      "start": 1336,
                      "end": 1348
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1355,
                            "end": 1358
                          },
                          "typeArguments": null,
                          "start": 1355,
                          "end": 1358
                        },
                        "start": 1353,
                        "end": 1358
                      },
                      "start": 1350,
                      "end": 1358
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "SourceInner",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1361,
                        "end": 1372
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Bound",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1373,
                              "end": 1378
                            },
                            "typeArguments": null,
                            "start": 1373,
                            "end": 1378
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Tag",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1380,
                              "end": 1383
                            },
                            "typeArguments": null,
                            "start": 1380,
                            "end": 1383
                          }
                        ],
                        "start": 1372,
                        "end": 1384
                      },
                      "start": 1361,
                      "end": 1384
                    },
                    "start": 1359,
                    "end": 1384
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1312,
                  "end": 1385
                }
              ],
              "start": 1302,
              "end": 1391
            },
            "declare": false,
            "start": 1271,
            "end": 1391
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TargetMiddle",
              "optional": false,
              "typeAnnotation": null,
              "start": 1406,
              "end": 1418
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1419,
                    "end": 1420
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1419,
                  "end": 1420
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1422,
                    "end": 1425
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1422,
                  "end": 1425
                }
              ],
              "start": 1418,
              "end": 1426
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
                    "name": "middle",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1437,
                    "end": 1443
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": {
                    "type": "TSTypeParameterDeclaration",
                    "params": [
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "Bound",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1444,
                          "end": 1449
                        },
                        "constraint": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "A",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1458,
                            "end": 1459
                          },
                          "typeArguments": null,
                          "start": 1458,
                          "end": 1459
                        },
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 1444,
                        "end": 1459
                      }
                    ],
                    "start": 1443,
                    "end": 1460
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Bound",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1468,
                            "end": 1473
                          },
                          "typeArguments": null,
                          "start": 1468,
                          "end": 1473
                        },
                        "start": 1466,
                        "end": 1473
                      },
                      "start": 1461,
                      "end": 1473
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1480,
                            "end": 1483
                          },
                          "typeArguments": null,
                          "start": 1480,
                          "end": 1483
                        },
                        "start": 1478,
                        "end": 1483
                      },
                      "start": 1475,
                      "end": 1483
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TargetInner",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1486,
                        "end": 1497
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Bound",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1498,
                              "end": 1503
                            },
                            "typeArguments": null,
                            "start": 1498,
                            "end": 1503
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Tag",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1505,
                              "end": 1508
                            },
                            "typeArguments": null,
                            "start": 1505,
                            "end": 1508
                          }
                        ],
                        "start": 1497,
                        "end": 1509
                      },
                      "start": 1486,
                      "end": 1509
                    },
                    "start": 1484,
                    "end": 1509
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1437,
                  "end": 1510
                }
              ],
              "start": 1427,
              "end": 1516
            },
            "declare": false,
            "start": 1396,
            "end": 1516
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "SourceInner",
              "optional": false,
              "typeAnnotation": null,
              "start": 1531,
              "end": 1542
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1543,
                    "end": 1544
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1543,
                  "end": 1544
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1546,
                    "end": 1549
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1546,
                  "end": 1549
                }
              ],
              "start": 1542,
              "end": 1550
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
                    "name": "inner",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1561,
                    "end": 1566
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                          "start": 1567,
                          "end": 1568
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 1567,
                        "end": 1568
                      }
                    ],
                    "start": 1566,
                    "end": 1569
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 1577,
                            "end": 1578
                          },
                          "typeArguments": null,
                          "start": 1577,
                          "end": 1578
                        },
                        "start": 1575,
                        "end": 1578
                      },
                      "start": 1570,
                      "end": 1578
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "captured",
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
                            "start": 1590,
                            "end": 1591
                          },
                          "typeArguments": null,
                          "start": 1590,
                          "end": 1591
                        },
                        "start": 1588,
                        "end": 1591
                      },
                      "start": 1580,
                      "end": 1591
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1598,
                            "end": 1601
                          },
                          "typeArguments": null,
                          "start": 1598,
                          "end": 1601
                        },
                        "start": 1596,
                        "end": 1601
                      },
                      "start": 1593,
                      "end": 1601
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "A",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1604,
                        "end": 1605
                      },
                      "typeArguments": null,
                      "start": 1604,
                      "end": 1605
                    },
                    "start": 1602,
                    "end": 1605
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1561,
                  "end": 1606
                }
              ],
              "start": 1551,
              "end": 1612
            },
            "declare": false,
            "start": 1521,
            "end": 1612
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TargetInner",
              "optional": false,
              "typeAnnotation": null,
              "start": 1627,
              "end": 1638
            },
            "typeParameters": {
              "type": "TSTypeParameterDeclaration",
              "params": [
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "A",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1639,
                    "end": 1640
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1639,
                  "end": 1640
                },
                {
                  "type": "TSTypeParameter",
                  "name": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1642,
                    "end": 1645
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1642,
                  "end": 1645
                }
              ],
              "start": 1638,
              "end": 1646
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
                    "name": "inner",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1657,
                    "end": 1662
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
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
                          "start": 1663,
                          "end": 1664
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 1663,
                        "end": 1664
                      }
                    ],
                    "start": 1662,
                    "end": 1665
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 1673,
                            "end": 1674
                          },
                          "typeArguments": null,
                          "start": 1673,
                          "end": 1674
                        },
                        "start": 1671,
                        "end": 1674
                      },
                      "start": 1666,
                      "end": 1674
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "captured",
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
                            "start": 1686,
                            "end": 1687
                          },
                          "typeArguments": null,
                          "start": 1686,
                          "end": 1687
                        },
                        "start": 1684,
                        "end": 1687
                      },
                      "start": 1676,
                      "end": 1687
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "tag",
                      "optional": false,
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Tag",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1694,
                            "end": 1697
                          },
                          "typeArguments": null,
                          "start": 1694,
                          "end": 1697
                        },
                        "start": 1692,
                        "end": 1697
                      },
                      "start": 1689,
                      "end": 1697
                    }
                  ],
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
                        "start": 1700,
                        "end": 1701
                      },
                      "typeArguments": null,
                      "start": 1700,
                      "end": 1701
                    },
                    "start": 1698,
                    "end": 1701
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1657,
                  "end": 1702
                }
              ],
              "start": 1647,
              "end": 1708
            },
            "declare": false,
            "start": 1617,
            "end": 1708
          },
          {
            "type": "VariableDeclaration",
            "kind": "let",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "source",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "SourceOuter",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1733,
                        "end": 1744
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": 0,
                              "raw": "0",
                              "start": 1745,
                              "end": 1746
                            },
                            "start": 1745,
                            "end": 1746
                          }
                        ],
                        "start": 1744,
                        "end": 1747
                      },
                      "start": 1733,
                      "end": 1747
                    },
                    "start": 1731,
                    "end": 1747
                  },
                  "start": 1725,
                  "end": 1747
                },
                "init": null,
                "definite": false,
                "start": 1725,
                "end": 1747
              }
            ],
            "declare": true,
            "start": 1713,
            "end": 1748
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
                  "name": "target",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "TargetOuter",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1767,
                        "end": 1778
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": 0,
                              "raw": "0",
                              "start": 1779,
                              "end": 1780
                            },
                            "start": 1779,
                            "end": 1780
                          }
                        ],
                        "start": 1778,
                        "end": 1781
                      },
                      "start": 1767,
                      "end": 1781
                    },
                    "start": 1765,
                    "end": 1781
                  },
                  "start": 1759,
                  "end": 1781
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "source",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1784,
                  "end": 1790
                },
                "definite": false,
                "start": 1759,
                "end": 1790
              }
            ],
            "declare": false,
            "start": 1753,
            "end": 1791
          }
        ],
        "start": 982,
        "end": 1802
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 959,
      "end": 1802
    },
    {
      "type": "TSModuleDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "boundBySibling",
        "optional": false,
        "typeAnnotation": null,
        "start": 1814,
        "end": 1828
      },
      "body": {
        "type": "TSModuleBlock",
        "body": [
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Source",
              "optional": false,
              "typeAnnotation": null,
              "start": 1894,
              "end": 1900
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
                    "start": 1901,
                    "end": 1902
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1901,
                  "end": 1902
                }
              ],
              "start": 1900,
              "end": 1903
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
                    "name": "backward",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1914,
                    "end": 1922
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": {
                    "type": "TSTypeParameterDeclaration",
                    "params": [
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "A",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1923,
                          "end": 1924
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 1923,
                        "end": 1924
                      },
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "B",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1926,
                          "end": 1927
                        },
                        "constraint": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "A",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1936,
                            "end": 1937
                          },
                          "typeArguments": null,
                          "start": 1936,
                          "end": 1937
                        },
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 1926,
                        "end": 1937
                      }
                    ],
                    "start": 1922,
                    "end": 1938
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 1946,
                            "end": 1947
                          },
                          "typeArguments": null,
                          "start": 1946,
                          "end": 1947
                        },
                        "start": 1944,
                        "end": 1947
                      },
                      "start": 1939,
                      "end": 1947
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "sub",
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
                            "start": 1954,
                            "end": 1955
                          },
                          "typeArguments": null,
                          "start": 1954,
                          "end": 1955
                        },
                        "start": 1952,
                        "end": 1955
                      },
                      "start": 1949,
                      "end": 1955
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "key",
                      "optional": false,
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
                            "start": 1962,
                            "end": 1963
                          },
                          "typeArguments": null,
                          "start": 1962,
                          "end": 1963
                        },
                        "start": 1960,
                        "end": 1963
                      },
                      "start": 1957,
                      "end": 1963
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "B",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1966,
                        "end": 1967
                      },
                      "typeArguments": null,
                      "start": 1966,
                      "end": 1967
                    },
                    "start": 1964,
                    "end": 1967
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 1914,
                  "end": 1968
                }
              ],
              "start": 1904,
              "end": 1974
            },
            "declare": false,
            "start": 1884,
            "end": 1974
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Target",
              "optional": false,
              "typeAnnotation": null,
              "start": 1989,
              "end": 1995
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
                    "start": 1996,
                    "end": 1997
                  },
                  "constraint": null,
                  "default": null,
                  "in": false,
                  "out": false,
                  "const": false,
                  "start": 1996,
                  "end": 1997
                }
              ],
              "start": 1995,
              "end": 1998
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
                    "name": "backward",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2009,
                    "end": 2017
                  },
                  "computed": false,
                  "optional": false,
                  "kind": "method",
                  "typeParameters": {
                    "type": "TSTypeParameterDeclaration",
                    "params": [
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "A",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2018,
                          "end": 2019
                        },
                        "constraint": null,
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 2018,
                        "end": 2019
                      },
                      {
                        "type": "TSTypeParameter",
                        "name": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "B",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2021,
                          "end": 2022
                        },
                        "constraint": {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "A",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 2031,
                            "end": 2032
                          },
                          "typeArguments": null,
                          "start": 2031,
                          "end": 2032
                        },
                        "default": null,
                        "in": false,
                        "out": false,
                        "const": false,
                        "start": 2021,
                        "end": 2032
                      }
                    ],
                    "start": 2017,
                    "end": 2033
                  },
                  "params": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "value",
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
                            "start": 2041,
                            "end": 2042
                          },
                          "typeArguments": null,
                          "start": 2041,
                          "end": 2042
                        },
                        "start": 2039,
                        "end": 2042
                      },
                      "start": 2034,
                      "end": 2042
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "sub",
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
                            "start": 2049,
                            "end": 2050
                          },
                          "typeArguments": null,
                          "start": 2049,
                          "end": 2050
                        },
                        "start": 2047,
                        "end": 2050
                      },
                      "start": 2044,
                      "end": 2050
                    },
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "key",
                      "optional": false,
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
                            "start": 2057,
                            "end": 2058
                          },
                          "typeArguments": null,
                          "start": 2057,
                          "end": 2058
                        },
                        "start": 2055,
                        "end": 2058
                      },
                      "start": 2052,
                      "end": 2058
                    }
                  ],
                  "returnType": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "A",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2061,
                        "end": 2062
                      },
                      "typeArguments": null,
                      "start": 2061,
                      "end": 2062
                    },
                    "start": 2059,
                    "end": 2062
                  },
                  "accessibility": null,
                  "readonly": false,
                  "static": false,
                  "start": 2009,
                  "end": 2063
                }
              ],
              "start": 1999,
              "end": 2069
            },
            "declare": false,
            "start": 1979,
            "end": 2069
          },
          {
            "type": "VariableDeclaration",
            "kind": "let",
            "declarations": [
              {
                "type": "VariableDeclarator",
                "id": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "source",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Source",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2094,
                        "end": 2100
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": 0,
                              "raw": "0",
                              "start": 2101,
                              "end": 2102
                            },
                            "start": 2101,
                            "end": 2102
                          }
                        ],
                        "start": 2100,
                        "end": 2103
                      },
                      "start": 2094,
                      "end": 2103
                    },
                    "start": 2092,
                    "end": 2103
                  },
                  "start": 2086,
                  "end": 2103
                },
                "init": null,
                "definite": false,
                "start": 2086,
                "end": 2103
              }
            ],
            "declare": true,
            "start": 2074,
            "end": 2104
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
                  "name": "target",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "Target",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2123,
                        "end": 2129
                      },
                      "typeArguments": {
                        "type": "TSTypeParameterInstantiation",
                        "params": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": 0,
                              "raw": "0",
                              "start": 2130,
                              "end": 2131
                            },
                            "start": 2130,
                            "end": 2131
                          }
                        ],
                        "start": 2129,
                        "end": 2132
                      },
                      "start": 2123,
                      "end": 2132
                    },
                    "start": 2121,
                    "end": 2132
                  },
                  "start": 2115,
                  "end": 2132
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "source",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2135,
                  "end": 2141
                },
                "definite": false,
                "start": 2115,
                "end": 2141
              }
            ],
            "declare": false,
            "start": 2109,
            "end": 2142
          }
        ],
        "start": 1829,
        "end": 2144
      },
      "kind": "namespace",
      "declare": false,
      "global": false,
      "start": 1804,
      "end": 2144
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 2144
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 96,
    "end": 105
  },
  {
    "type": "Identifier",
    "value": "returnsOuter",
    "start": 106,
    "end": 118
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 119,
    "end": 120
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 180,
    "end": 189
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 190,
    "end": 191
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 191,
    "end": 192
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 192,
    "end": 193
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 193,
    "end": 194
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 195,
    "end": 196
  },
  {
    "type": "Identifier",
    "value": "h",
    "start": 205,
    "end": 206
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 206,
    "end": 207
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 207,
    "end": 208
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 208,
    "end": 209
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 209,
    "end": 210
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 210,
    "end": 211
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 211,
    "end": 212
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 213,
    "end": 214
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 214,
    "end": 215
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 216,
    "end": 217
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 217,
    "end": 218
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 219,
    "end": 220
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 220,
    "end": 221
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 221,
    "end": 222
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 223,
    "end": 224
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 224,
    "end": 225
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 225,
    "end": 226
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 226,
    "end": 227
  },
  {
    "type": "Punctuator",
    "value": ">",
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
    "type": "Identifier",
    "value": "T",
    "start": 230,
    "end": 231
  },
  {
    "type": "Punctuator",
    "value": "]",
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
    "type": "Punctuator",
    "value": "}",
    "start": 238,
    "end": 239
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 244,
    "end": 253
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 254,
    "end": 255
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 255,
    "end": 256
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 256,
    "end": 257
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 257,
    "end": 258
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 259,
    "end": 260
  },
  {
    "type": "Identifier",
    "value": "h",
    "start": 269,
    "end": 270
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 270,
    "end": 271
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 271,
    "end": 272
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 272,
    "end": 273
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 273,
    "end": 274
  },
  {
    "type": "Identifier",
    "value": "a",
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
    "value": "M",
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
    "type": "Identifier",
    "value": "b",
    "start": 280,
    "end": 281
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 281,
    "end": 282
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 283,
    "end": 284
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 284,
    "end": 285
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 285,
    "end": 286
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 287,
    "end": 288
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 288,
    "end": 289
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 289,
    "end": 290
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 290,
    "end": 291
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 291,
    "end": 292
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 292,
    "end": 293
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 294,
    "end": 295
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 296,
    "end": 297
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 298,
    "end": 304
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 304,
    "end": 305
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 305,
    "end": 306
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 311,
    "end": 312
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 317,
    "end": 324
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 325,
    "end": 328
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 329,
    "end": 330
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 330,
    "end": 331
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 332,
    "end": 333
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 333,
    "end": 334
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 334,
    "end": 340
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 340,
    "end": 341
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 341,
    "end": 342
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 347,
    "end": 352
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 353,
    "end": 354
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 354,
    "end": 355
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 356,
    "end": 357
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 357,
    "end": 358
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 358,
    "end": 364
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 364,
    "end": 365
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 366,
    "end": 367
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 368,
    "end": 369
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 369,
    "end": 370
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 380,
    "end": 381
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 383,
    "end": 392
  },
  {
    "type": "Identifier",
    "value": "sourceReturnsOuter",
    "start": 393,
    "end": 411
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 412,
    "end": 413
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 506,
    "end": 515
  },
  {
    "type": "Identifier",
    "value": "SourceOuter",
    "start": 516,
    "end": 527
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 527,
    "end": 528
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 528,
    "end": 531
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 531,
    "end": 532
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 533,
    "end": 534
  },
  {
    "type": "Identifier",
    "value": "outer",
    "start": 543,
    "end": 548
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 548,
    "end": 549
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 549,
    "end": 550
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 550,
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
    "value": "value",
    "start": 552,
    "end": 557
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 557,
    "end": 558
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 559,
    "end": 560
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 560,
    "end": 561
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 562,
    "end": 565
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 565,
    "end": 566
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 567,
    "end": 570
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 570,
    "end": 571
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 571,
    "end": 572
  },
  {
    "type": "Identifier",
    "value": "SourceInner",
    "start": 573,
    "end": 584
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 584,
    "end": 585
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 585,
    "end": 586
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 586,
    "end": 587
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 588,
    "end": 591
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 591,
    "end": 592
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 592,
    "end": 593
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 598,
    "end": 599
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 604,
    "end": 613
  },
  {
    "type": "Identifier",
    "value": "TargetOuter",
    "start": 614,
    "end": 625
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 625,
    "end": 626
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 626,
    "end": 629
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 629,
    "end": 630
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 631,
    "end": 632
  },
  {
    "type": "Identifier",
    "value": "outer",
    "start": 641,
    "end": 646
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 646,
    "end": 647
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 647,
    "end": 648
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 648,
    "end": 649
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 649,
    "end": 650
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 650,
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
    "value": "T",
    "start": 657,
    "end": 658
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 658,
    "end": 659
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 660,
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
    "value": "Tag",
    "start": 665,
    "end": 668
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 668,
    "end": 669
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 669,
    "end": 670
  },
  {
    "type": "Identifier",
    "value": "TargetInner",
    "start": 671,
    "end": 682
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 682,
    "end": 683
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 683,
    "end": 684
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 684,
    "end": 685
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 686,
    "end": 689
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 689,
    "end": 690
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 690,
    "end": 691
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 696,
    "end": 697
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 702,
    "end": 711
  },
  {
    "type": "Identifier",
    "value": "SourceInner",
    "start": 712,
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
    "value": "A",
    "start": 724,
    "end": 725
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 725,
    "end": 726
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 727,
    "end": 730
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 730,
    "end": 731
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 732,
    "end": 733
  },
  {
    "type": "Identifier",
    "value": "inner",
    "start": 742,
    "end": 747
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 747,
    "end": 748
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 748,
    "end": 749
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 749,
    "end": 750
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 750,
    "end": 751
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 751,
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
    "value": "T",
    "start": 758,
    "end": 759
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 759,
    "end": 760
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 761,
    "end": 764
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 764,
    "end": 765
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 766,
    "end": 769
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 769,
    "end": 770
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 770,
    "end": 771
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 772,
    "end": 773
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 773,
    "end": 774
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 779,
    "end": 780
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 785,
    "end": 794
  },
  {
    "type": "Identifier",
    "value": "TargetInner",
    "start": 795,
    "end": 806
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 806,
    "end": 807
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 807,
    "end": 808
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 808,
    "end": 809
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 810,
    "end": 813
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 813,
    "end": 814
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 815,
    "end": 816
  },
  {
    "type": "Identifier",
    "value": "inner",
    "start": 825,
    "end": 830
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 830,
    "end": 831
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 831,
    "end": 832
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 832,
    "end": 833
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 833,
    "end": 834
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 834,
    "end": 839
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 839,
    "end": 840
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 841,
    "end": 842
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 842,
    "end": 843
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 844,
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
    "value": "Tag",
    "start": 849,
    "end": 852
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 852,
    "end": 853
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 853,
    "end": 854
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 855,
    "end": 856
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 856,
    "end": 857
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 862,
    "end": 863
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 868,
    "end": 875
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 876,
    "end": 879
  },
  {
    "type": "Identifier",
    "value": "source",
    "start": 880,
    "end": 886
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 886,
    "end": 887
  },
  {
    "type": "Identifier",
    "value": "SourceOuter",
    "start": 888,
    "end": 899
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 899,
    "end": 900
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 900,
    "end": 901
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 901,
    "end": 902
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 902,
    "end": 903
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 908,
    "end": 913
  },
  {
    "type": "Identifier",
    "value": "target",
    "start": 914,
    "end": 920
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 920,
    "end": 921
  },
  {
    "type": "Identifier",
    "value": "TargetOuter",
    "start": 922,
    "end": 933
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 933,
    "end": 934
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 934,
    "end": 935
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 935,
    "end": 936
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 937,
    "end": 938
  },
  {
    "type": "Identifier",
    "value": "source",
    "start": 939,
    "end": 945
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 945,
    "end": 946
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 956,
    "end": 957
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 959,
    "end": 968
  },
  {
    "type": "Identifier",
    "value": "boundByOuter",
    "start": 969,
    "end": 981
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 982,
    "end": 983
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1073,
    "end": 1082
  },
  {
    "type": "Identifier",
    "value": "SourceOuter",
    "start": 1083,
    "end": 1094
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1094,
    "end": 1095
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1095,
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
    "value": "{",
    "start": 1100,
    "end": 1101
  },
  {
    "type": "Identifier",
    "value": "outer",
    "start": 1110,
    "end": 1115
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1115,
    "end": 1116
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1116,
    "end": 1117
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1117,
    "end": 1118
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1118,
    "end": 1119
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1119,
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
    "value": "T",
    "start": 1126,
    "end": 1127
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1127,
    "end": 1128
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 1129,
    "end": 1132
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1132,
    "end": 1133
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1134,
    "end": 1137
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1137,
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
    "value": "SourceMiddle",
    "start": 1140,
    "end": 1152
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1152,
    "end": 1153
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1153,
    "end": 1154
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1154,
    "end": 1155
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1156,
    "end": 1159
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1159,
    "end": 1160
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1160,
    "end": 1161
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1166,
    "end": 1167
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1172,
    "end": 1181
  },
  {
    "type": "Identifier",
    "value": "TargetOuter",
    "start": 1182,
    "end": 1193
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1193,
    "end": 1194
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1194,
    "end": 1197
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1197,
    "end": 1198
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1199,
    "end": 1200
  },
  {
    "type": "Identifier",
    "value": "outer",
    "start": 1209,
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
    "value": "(",
    "start": 1217,
    "end": 1218
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1218,
    "end": 1223
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1223,
    "end": 1224
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1225,
    "end": 1226
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1226,
    "end": 1227
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 1228,
    "end": 1231
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1231,
    "end": 1232
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1233,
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
    "value": ":",
    "start": 1237,
    "end": 1238
  },
  {
    "type": "Identifier",
    "value": "TargetMiddle",
    "start": 1239,
    "end": 1251
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1251,
    "end": 1252
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1252,
    "end": 1253
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1253,
    "end": 1254
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1255,
    "end": 1258
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1258,
    "end": 1259
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1259,
    "end": 1260
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1265,
    "end": 1266
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1271,
    "end": 1280
  },
  {
    "type": "Identifier",
    "value": "SourceMiddle",
    "start": 1281,
    "end": 1293
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1293,
    "end": 1294
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1294,
    "end": 1295
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1295,
    "end": 1296
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1297,
    "end": 1300
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1300,
    "end": 1301
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1302,
    "end": 1303
  },
  {
    "type": "Identifier",
    "value": "middle",
    "start": 1312,
    "end": 1318
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1318,
    "end": 1319
  },
  {
    "type": "Identifier",
    "value": "Bound",
    "start": 1319,
    "end": 1324
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1325,
    "end": 1332
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1333,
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
    "value": "(",
    "start": 1335,
    "end": 1336
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1336,
    "end": 1341
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1341,
    "end": 1342
  },
  {
    "type": "Identifier",
    "value": "Bound",
    "start": 1343,
    "end": 1348
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1348,
    "end": 1349
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 1350,
    "end": 1353
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1353,
    "end": 1354
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1355,
    "end": 1358
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1358,
    "end": 1359
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1359,
    "end": 1360
  },
  {
    "type": "Identifier",
    "value": "SourceInner",
    "start": 1361,
    "end": 1372
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1372,
    "end": 1373
  },
  {
    "type": "Identifier",
    "value": "Bound",
    "start": 1373,
    "end": 1378
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1378,
    "end": 1379
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1380,
    "end": 1383
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1383,
    "end": 1384
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1384,
    "end": 1385
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1390,
    "end": 1391
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1396,
    "end": 1405
  },
  {
    "type": "Identifier",
    "value": "TargetMiddle",
    "start": 1406,
    "end": 1418
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1418,
    "end": 1419
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1419,
    "end": 1420
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1420,
    "end": 1421
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1422,
    "end": 1425
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1425,
    "end": 1426
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1427,
    "end": 1428
  },
  {
    "type": "Identifier",
    "value": "middle",
    "start": 1437,
    "end": 1443
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1443,
    "end": 1444
  },
  {
    "type": "Identifier",
    "value": "Bound",
    "start": 1444,
    "end": 1449
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1450,
    "end": 1457
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1458,
    "end": 1459
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1459,
    "end": 1460
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1460,
    "end": 1461
  },
  {
    "type": "Identifier",
    "value": "value",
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
    "value": "Bound",
    "start": 1468,
    "end": 1473
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1473,
    "end": 1474
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 1475,
    "end": 1478
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1478,
    "end": 1479
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1480,
    "end": 1483
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1483,
    "end": 1484
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1484,
    "end": 1485
  },
  {
    "type": "Identifier",
    "value": "TargetInner",
    "start": 1486,
    "end": 1497
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1497,
    "end": 1498
  },
  {
    "type": "Identifier",
    "value": "Bound",
    "start": 1498,
    "end": 1503
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1503,
    "end": 1504
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1505,
    "end": 1508
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1508,
    "end": 1509
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1509,
    "end": 1510
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1515,
    "end": 1516
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1521,
    "end": 1530
  },
  {
    "type": "Identifier",
    "value": "SourceInner",
    "start": 1531,
    "end": 1542
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1542,
    "end": 1543
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1543,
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
    "value": "Tag",
    "start": 1546,
    "end": 1549
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1549,
    "end": 1550
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1551,
    "end": 1552
  },
  {
    "type": "Identifier",
    "value": "inner",
    "start": 1561,
    "end": 1566
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1566,
    "end": 1567
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1567,
    "end": 1568
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1568,
    "end": 1569
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1569,
    "end": 1570
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1570,
    "end": 1575
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1575,
    "end": 1576
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1577,
    "end": 1578
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1578,
    "end": 1579
  },
  {
    "type": "Identifier",
    "value": "captured",
    "start": 1580,
    "end": 1588
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1588,
    "end": 1589
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1590,
    "end": 1591
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1591,
    "end": 1592
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 1593,
    "end": 1596
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1596,
    "end": 1597
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1598,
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
    "type": "Identifier",
    "value": "A",
    "start": 1604,
    "end": 1605
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1605,
    "end": 1606
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1611,
    "end": 1612
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1617,
    "end": 1626
  },
  {
    "type": "Identifier",
    "value": "TargetInner",
    "start": 1627,
    "end": 1638
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1638,
    "end": 1639
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1639,
    "end": 1640
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1640,
    "end": 1641
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1642,
    "end": 1645
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1645,
    "end": 1646
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1647,
    "end": 1648
  },
  {
    "type": "Identifier",
    "value": "inner",
    "start": 1657,
    "end": 1662
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1662,
    "end": 1663
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1663,
    "end": 1664
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1664,
    "end": 1665
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1665,
    "end": 1666
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1666,
    "end": 1671
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1671,
    "end": 1672
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1673,
    "end": 1674
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1674,
    "end": 1675
  },
  {
    "type": "Identifier",
    "value": "captured",
    "start": 1676,
    "end": 1684
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1684,
    "end": 1685
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1686,
    "end": 1687
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1687,
    "end": 1688
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 1689,
    "end": 1692
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1692,
    "end": 1693
  },
  {
    "type": "Identifier",
    "value": "Tag",
    "start": 1694,
    "end": 1697
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1697,
    "end": 1698
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1698,
    "end": 1699
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 1700,
    "end": 1701
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1701,
    "end": 1702
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1707,
    "end": 1708
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1713,
    "end": 1720
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 1721,
    "end": 1724
  },
  {
    "type": "Identifier",
    "value": "source",
    "start": 1725,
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
    "value": "SourceOuter",
    "start": 1733,
    "end": 1744
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1744,
    "end": 1745
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1745,
    "end": 1746
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1746,
    "end": 1747
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1747,
    "end": 1748
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1753,
    "end": 1758
  },
  {
    "type": "Identifier",
    "value": "target",
    "start": 1759,
    "end": 1765
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1765,
    "end": 1766
  },
  {
    "type": "Identifier",
    "value": "TargetOuter",
    "start": 1767,
    "end": 1778
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1778,
    "end": 1779
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1779,
    "end": 1780
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1780,
    "end": 1781
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1782,
    "end": 1783
  },
  {
    "type": "Identifier",
    "value": "source",
    "start": 1784,
    "end": 1790
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1790,
    "end": 1791
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1801,
    "end": 1802
  },
  {
    "type": "Identifier",
    "value": "namespace",
    "start": 1804,
    "end": 1813
  },
  {
    "type": "Identifier",
    "value": "boundBySibling",
    "start": 1814,
    "end": 1828
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1829,
    "end": 1830
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1884,
    "end": 1893
  },
  {
    "type": "Identifier",
    "value": "Source",
    "start": 1894,
    "end": 1900
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1900,
    "end": 1901
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1901,
    "end": 1902
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1902,
    "end": 1903
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1904,
    "end": 1905
  },
  {
    "type": "Identifier",
    "value": "backward",
    "start": 1914,
    "end": 1922
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1922,
    "end": 1923
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1923,
    "end": 1924
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1924,
    "end": 1925
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1926,
    "end": 1927
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1928,
    "end": 1935
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1936,
    "end": 1937
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1937,
    "end": 1938
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1938,
    "end": 1939
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 1939,
    "end": 1944
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1944,
    "end": 1945
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 1946,
    "end": 1947
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1947,
    "end": 1948
  },
  {
    "type": "Identifier",
    "value": "sub",
    "start": 1949,
    "end": 1952
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1952,
    "end": 1953
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1954,
    "end": 1955
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1955,
    "end": 1956
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 1957,
    "end": 1960
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1960,
    "end": 1961
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1962,
    "end": 1963
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1963,
    "end": 1964
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1964,
    "end": 1965
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 1966,
    "end": 1967
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1967,
    "end": 1968
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1973,
    "end": 1974
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 1979,
    "end": 1988
  },
  {
    "type": "Identifier",
    "value": "Target",
    "start": 1989,
    "end": 1995
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 1995,
    "end": 1996
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 1996,
    "end": 1997
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 1997,
    "end": 1998
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1999,
    "end": 2000
  },
  {
    "type": "Identifier",
    "value": "backward",
    "start": 2009,
    "end": 2017
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2017,
    "end": 2018
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 2018,
    "end": 2019
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2019,
    "end": 2020
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 2021,
    "end": 2022
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2023,
    "end": 2030
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 2031,
    "end": 2032
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2032,
    "end": 2033
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2033,
    "end": 2034
  },
  {
    "type": "Identifier",
    "value": "value",
    "start": 2034,
    "end": 2039
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2039,
    "end": 2040
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 2041,
    "end": 2042
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2042,
    "end": 2043
  },
  {
    "type": "Identifier",
    "value": "sub",
    "start": 2044,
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
    "value": "B",
    "start": 2049,
    "end": 2050
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2050,
    "end": 2051
  },
  {
    "type": "Identifier",
    "value": "key",
    "start": 2052,
    "end": 2055
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2055,
    "end": 2056
  },
  {
    "type": "Identifier",
    "value": "K",
    "start": 2057,
    "end": 2058
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2058,
    "end": 2059
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2059,
    "end": 2060
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 2061,
    "end": 2062
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2062,
    "end": 2063
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2068,
    "end": 2069
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2074,
    "end": 2081
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 2082,
    "end": 2085
  },
  {
    "type": "Identifier",
    "value": "source",
    "start": 2086,
    "end": 2092
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2092,
    "end": 2093
  },
  {
    "type": "Identifier",
    "value": "Source",
    "start": 2094,
    "end": 2100
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2100,
    "end": 2101
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 2101,
    "end": 2102
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2102,
    "end": 2103
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2103,
    "end": 2104
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2109,
    "end": 2114
  },
  {
    "type": "Identifier",
    "value": "target",
    "start": 2115,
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
    "value": "Target",
    "start": 2123,
    "end": 2129
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2129,
    "end": 2130
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 2130,
    "end": 2131
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2131,
    "end": 2132
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2133,
    "end": 2134
  },
  {
    "type": "Identifier",
    "value": "source",
    "start": 2135,
    "end": 2141
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2141,
    "end": 2142
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2143,
    "end": 2144
  }
]
```
