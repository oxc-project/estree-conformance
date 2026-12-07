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
        "name": "c",
        "optional": false,
        "typeAnnotation": null,
        "start": 17,
        "end": 18
      },
      "generator": false,
      "async": false,
      "declare": true,
      "typeParameters": null,
      "params": [],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSBooleanKeyword",
          "start": 22,
          "end": 29
        },
        "start": 20,
        "end": 29
      },
      "body": null,
      "expression": false,
      "start": 0,
      "end": 30
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "d",
        "optional": false,
        "typeAnnotation": null,
        "start": 48,
        "end": 49
      },
      "generator": false,
      "async": false,
      "declare": true,
      "typeParameters": null,
      "params": [],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSUnionType",
          "types": [
            {
              "type": "TSBooleanKeyword",
              "start": 53,
              "end": 60
            },
            {
              "type": "TSUndefinedKeyword",
              "start": 63,
              "end": 72
            }
          ],
          "start": 53,
          "end": 72
        },
        "start": 51,
        "end": 72
      },
      "body": null,
      "expression": false,
      "start": 31,
      "end": 73
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "u",
        "optional": false,
        "typeAnnotation": null,
        "start": 91,
        "end": 92
      },
      "generator": false,
      "async": false,
      "declare": true,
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
              "type": "TSUndefinedKeyword",
              "start": 96,
              "end": 105
            },
            "start": 94,
            "end": 105
          },
          "start": 93,
          "end": 105
        }
      ],
      "returnType": {
        "type": "TSTypeAnnotation",
        "typeAnnotation": {
          "type": "TSBooleanKeyword",
          "start": 108,
          "end": 115
        },
        "start": 106,
        "end": 115
      },
      "body": null,
      "expression": false,
      "start": 74,
      "end": 116
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f1",
        "optional": false,
        "typeAnnotation": null,
        "start": 184,
        "end": 186
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "CallExpression",
                "callee": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "c",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 202,
                  "end": 203
                },
                "typeArguments": null,
                "arguments": [],
                "optional": false,
                "start": 202,
                "end": 205
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 210,
                    "end": 211
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 210,
                  "end": 213
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 217,
                  "end": 221
                },
                "start": 210,
                "end": 221
              },
              "start": 202,
              "end": 222
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 224,
              "end": 226
            },
            "start": 195,
            "end": 226
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 231,
                "end": 232
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 231,
              "end": 234
            },
            "directive": null,
            "start": 231,
            "end": 235
          }
        ],
        "start": 189,
        "end": 250
      },
      "expression": false,
      "start": 175,
      "end": 250
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f2",
        "optional": false,
        "typeAnnotation": null,
        "start": 261,
        "end": 263
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 267,
                    "end": 269
                  },
                  "start": 267,
                  "end": 269
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 272,
                  "end": 281
                }
              ],
              "start": 267,
              "end": 281
            },
            "start": 265,
            "end": 281
          },
          "start": 264,
          "end": 281
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSBooleanKeyword",
              "start": 286,
              "end": 293
            },
            "start": 284,
            "end": 293
          },
          "start": 283,
          "end": 293
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "a",
                "optional": false,
                "typeAnnotation": null,
                "start": 305,
                "end": 306
              },
              "operator": "??",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "b",
                "optional": false,
                "typeAnnotation": null,
                "start": 310,
                "end": 311
              },
              "start": 305,
              "end": 311
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [],
              "start": 313,
              "end": 315
            },
            "alternate": {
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
                            "type": "TSUndefinedKeyword",
                            "start": 340,
                            "end": 349
                          },
                          "start": 338,
                          "end": 349
                        },
                        "start": 337,
                        "end": 349
                      },
                      "init": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "a",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 352,
                        "end": 353
                      },
                      "definite": false,
                      "start": 337,
                      "end": 353
                    }
                  ],
                  "declare": false,
                  "start": 331,
                  "end": 354
                }
              ],
              "start": 321,
              "end": 369
            },
            "start": 301,
            "end": 369
          }
        ],
        "start": 295,
        "end": 371
      },
      "expression": false,
      "start": 252,
      "end": 371
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f3",
        "optional": false,
        "typeAnnotation": null,
        "start": 433,
        "end": 435
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSUnionType",
              "types": [
                {
                  "type": "TSBooleanKeyword",
                  "start": 439,
                  "end": 446
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 449,
                  "end": 458
                }
              ],
              "start": 439,
              "end": 458
            },
            "start": 437,
            "end": 458
          },
          "start": 436,
          "end": 458
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSBooleanKeyword",
              "start": 463,
              "end": 470
            },
            "start": 461,
            "end": 470
          },
          "start": 460,
          "end": 470
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "a",
                "optional": false,
                "typeAnnotation": null,
                "start": 482,
                "end": 483
              },
              "operator": "??",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "b",
                "optional": false,
                "typeAnnotation": null,
                "start": 487,
                "end": 488
              },
              "start": 482,
              "end": 488
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 500,
                    "end": 501
                  },
                  "directive": null,
                  "start": 500,
                  "end": 502
                }
              ],
              "start": 490,
              "end": 531
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 551,
                    "end": 552
                  },
                  "directive": null,
                  "start": 551,
                  "end": 553
                }
              ],
              "start": 541,
              "end": 580
            },
            "start": 478,
            "end": 580
          }
        ],
        "start": 472,
        "end": 582
      },
      "expression": false,
      "start": 424,
      "end": 582
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f4",
        "optional": false,
        "typeAnnotation": null,
        "start": 593,
        "end": 595
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSUnionType",
              "types": [
                {
                  "type": "TSStringKeyword",
                  "start": 599,
                  "end": 605
                },
                {
                  "type": "TSNumberKeyword",
                  "start": 608,
                  "end": 614
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 617,
                  "end": 626
                }
              ],
              "start": 599,
              "end": 626
            },
            "start": 597,
            "end": 626
          },
          "start": 596,
          "end": 626
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "a",
                "optional": false,
                "typeAnnotation": null,
                "start": 638,
                "end": 639
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 644,
                    "end": 645
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 644,
                  "end": 647
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 651,
                  "end": 655
                },
                "start": 644,
                "end": 655
              },
              "start": 638,
              "end": 656
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 668,
                    "end": 669
                  },
                  "directive": null,
                  "start": 668,
                  "end": 670
                }
              ],
              "start": 658,
              "end": 707
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 727,
                    "end": 728
                  },
                  "directive": null,
                  "start": 727,
                  "end": 729
                }
              ],
              "start": 717,
              "end": 754
            },
            "start": 634,
            "end": 754
          }
        ],
        "start": 628,
        "end": 756
      },
      "expression": false,
      "start": 584,
      "end": 756
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f5",
        "optional": false,
        "typeAnnotation": null,
        "start": 767,
        "end": 769
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSUnionType",
              "types": [
                {
                  "type": "TSObjectKeyword",
                  "start": 773,
                  "end": 779
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 782,
                  "end": 791
                }
              ],
              "start": 773,
              "end": 791
            },
            "start": 771,
            "end": 791
          },
          "start": 770,
          "end": 791
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSBooleanKeyword",
              "start": 796,
              "end": 803
            },
            "start": 794,
            "end": 803
          },
          "start": 793,
          "end": 803
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "a",
                "optional": false,
                "typeAnnotation": null,
                "start": 815,
                "end": 816
              },
              "operator": "??",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "b",
                "optional": false,
                "typeAnnotation": null,
                "start": 820,
                "end": 821
              },
              "start": 815,
              "end": 821
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [],
              "start": 823,
              "end": 825
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 845,
                    "end": 846
                  },
                  "directive": null,
                  "start": 845,
                  "end": 847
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
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": false,
                              "raw": "false",
                              "start": 878,
                              "end": 883
                            },
                            "start": 878,
                            "end": 883
                          },
                          "start": 876,
                          "end": 883
                        },
                        "start": 875,
                        "end": 883
                      },
                      "init": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "b",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 886,
                        "end": 887
                      },
                      "definite": false,
                      "start": 875,
                      "end": 887
                    }
                  ],
                  "declare": false,
                  "start": 869,
                  "end": 888
                }
              ],
              "start": 835,
              "end": 943
            },
            "start": 811,
            "end": 943
          }
        ],
        "start": 805,
        "end": 945
      },
      "expression": false,
      "start": 758,
      "end": 945
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f6",
        "optional": false,
        "typeAnnotation": null,
        "start": 956,
        "end": 958
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "o",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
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
                    "name": "p",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 964,
                    "end": 965
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNumberKeyword",
                      "start": 968,
                      "end": 974
                    },
                    "start": 966,
                    "end": 974
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 964,
                  "end": 974
                }
              ],
              "start": 962,
              "end": 976
            },
            "start": 960,
            "end": 976
          },
          "start": 959,
          "end": 976
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSBooleanKeyword",
              "start": 981,
              "end": 988
            },
            "start": 979,
            "end": 988
          },
          "start": 978,
          "end": 988
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "MemberExpression",
                "object": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "o",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1000,
                  "end": 1001
                },
                "property": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "p",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1002,
                  "end": 1003
                },
                "optional": false,
                "computed": false,
                "start": 1000,
                "end": 1003
              },
              "operator": "??",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "b",
                "optional": false,
                "typeAnnotation": null,
                "start": 1007,
                "end": 1008
              },
              "start": 1000,
              "end": 1008
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [],
              "start": 1010,
              "end": 1012
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "MemberExpression",
                    "object": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "o",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1032,
                      "end": 1033
                    },
                    "property": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "p",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1034,
                      "end": 1035
                    },
                    "optional": false,
                    "computed": false,
                    "start": 1032,
                    "end": 1035
                  },
                  "directive": null,
                  "start": 1032,
                  "end": 1036
                }
              ],
              "start": 1022,
              "end": 1064
            },
            "start": 996,
            "end": 1064
          }
        ],
        "start": 990,
        "end": 1066
      },
      "expression": false,
      "start": 947,
      "end": 1066
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f7",
        "optional": false,
        "typeAnnotation": null,
        "start": 1077,
        "end": 1079
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 1083,
                    "end": 1085
                  },
                  "start": 1083,
                  "end": 1085
                },
                {
                  "type": "TSBooleanKeyword",
                  "start": 1088,
                  "end": 1095
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 1098,
                  "end": 1107
                }
              ],
              "start": 1083,
              "end": 1107
            },
            "start": 1081,
            "end": 1107
          },
          "start": 1080,
          "end": 1107
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSBooleanKeyword",
              "start": 1112,
              "end": 1119
            },
            "start": 1110,
            "end": 1119
          },
          "start": 1109,
          "end": 1119
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "AssignmentExpression",
              "operator": "??=",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "a",
                "optional": false,
                "typeAnnotation": null,
                "start": 1131,
                "end": 1132
              },
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "b",
                "optional": false,
                "typeAnnotation": null,
                "start": 1137,
                "end": 1138
              },
              "start": 1131,
              "end": 1138
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1150,
                    "end": 1151
                  },
                  "directive": null,
                  "start": 1150,
                  "end": 1152
                }
              ],
              "start": 1140,
              "end": 1174
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1194,
                    "end": 1195
                  },
                  "directive": null,
                  "start": 1194,
                  "end": 1196
                }
              ],
              "start": 1184,
              "end": 1216
            },
            "start": 1127,
            "end": 1216
          }
        ],
        "start": 1121,
        "end": 1218
      },
      "expression": false,
      "start": 1068,
      "end": 1218
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f8",
        "optional": false,
        "typeAnnotation": null,
        "start": 1255,
        "end": 1257
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Literal",
                "value": true,
                "raw": "true",
                "start": 1273,
                "end": 1277
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1282,
                    "end": 1283
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1282,
                  "end": 1285
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 1289,
                  "end": 1293
                },
                "start": 1282,
                "end": 1293
              },
              "start": 1273,
              "end": 1294
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 1296,
              "end": 1298
            },
            "start": 1266,
            "end": 1298
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 1303,
                "end": 1304
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 1303,
              "end": 1306
            },
            "directive": null,
            "start": 1303,
            "end": 1307
          }
        ],
        "start": 1260,
        "end": 1324
      },
      "expression": false,
      "start": 1246,
      "end": 1324
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f9",
        "optional": false,
        "typeAnnotation": null,
        "start": 1335,
        "end": 1337
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Literal",
                "value": false,
                "raw": "false",
                "start": 1353,
                "end": 1358
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1363,
                    "end": 1364
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1363,
                  "end": 1366
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 1370,
                  "end": 1374
                },
                "start": 1363,
                "end": 1374
              },
              "start": 1353,
              "end": 1375
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 1377,
              "end": 1379
            },
            "start": 1346,
            "end": 1379
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 1384,
                "end": 1385
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 1384,
              "end": 1387
            },
            "directive": null,
            "start": 1384,
            "end": 1388
          }
        ],
        "start": 1340,
        "end": 1403
      },
      "expression": false,
      "start": 1326,
      "end": 1403
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f10",
        "optional": false,
        "typeAnnotation": null,
        "start": 1414,
        "end": 1417
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 1433,
                "end": 1437
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1442,
                    "end": 1443
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1442,
                  "end": 1445
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 1449,
                  "end": 1453
                },
                "start": 1442,
                "end": 1453
              },
              "start": 1433,
              "end": 1454
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 1456,
              "end": 1458
            },
            "start": 1426,
            "end": 1458
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 1463,
                "end": 1464
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 1463,
              "end": 1466
            },
            "directive": null,
            "start": 1463,
            "end": 1467
          }
        ],
        "start": 1420,
        "end": 1484
      },
      "expression": false,
      "start": 1405,
      "end": 1484
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f11",
        "optional": false,
        "typeAnnotation": null,
        "start": 1521,
        "end": 1524
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1541,
                    "end": 1542
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1541,
                  "end": 1544
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": 0,
                  "raw": "0",
                  "start": 1548,
                  "end": 1549
                },
                "start": 1541,
                "end": 1549
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1555,
                    "end": 1556
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1555,
                  "end": 1558
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 1562,
                  "end": 1566
                },
                "start": 1555,
                "end": 1566
              },
              "start": 1540,
              "end": 1567
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 1569,
              "end": 1571
            },
            "start": 1533,
            "end": 1571
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 1576,
                "end": 1577
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 1576,
              "end": 1579
            },
            "directive": null,
            "start": 1576,
            "end": 1580
          }
        ],
        "start": 1527,
        "end": 1595
      },
      "expression": false,
      "start": 1512,
      "end": 1595
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f12",
        "optional": false,
        "typeAnnotation": null,
        "start": 1606,
        "end": 1609
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "d",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1625,
                    "end": 1626
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1625,
                  "end": 1628
                },
                "operator": "??",
                "right": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "d",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1632,
                    "end": 1633
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1632,
                  "end": 1635
                },
                "start": 1625,
                "end": 1635
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1640,
                    "end": 1641
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 1640,
                  "end": 1643
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 1647,
                  "end": 1651
                },
                "start": 1640,
                "end": 1651
              },
              "start": 1625,
              "end": 1652
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 1654,
              "end": 1656
            },
            "start": 1618,
            "end": 1656
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 1661,
                "end": 1662
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 1661,
              "end": 1664
            },
            "directive": null,
            "start": 1661,
            "end": 1665
          }
        ],
        "start": 1612,
        "end": 1680
      },
      "expression": false,
      "start": 1597,
      "end": 1680
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f13",
        "optional": false,
        "typeAnnotation": null,
        "start": 1691,
        "end": 1694
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 1698,
                    "end": 1700
                  },
                  "start": 1698,
                  "end": 1700
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 1703,
                  "end": 1712
                }
              ],
              "start": 1698,
              "end": 1712
            },
            "start": 1696,
            "end": 1712
          },
          "start": 1695,
          "end": 1712
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 1717,
                    "end": 1719
                  },
                  "start": 1717,
                  "end": 1719
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 1722,
                  "end": 1731
                }
              ],
              "start": 1717,
              "end": 1731
            },
            "start": 1715,
            "end": 1731
          },
          "start": 1714,
          "end": 1731
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "LogicalExpression",
                "left": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1743,
                  "end": 1744
                },
                "operator": "??",
                "right": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "b",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1748,
                  "end": 1749
                },
                "start": 1743,
                "end": 1749
              },
              "operator": "??",
              "right": {
                "type": "CallExpression",
                "callee": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "u",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1753,
                  "end": 1754
                },
                "typeArguments": null,
                "arguments": [
                  {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1755,
                    "end": 1756
                  }
                ],
                "optional": false,
                "start": 1753,
                "end": 1757
              },
              "start": 1743,
              "end": 1757
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1769,
                    "end": 1770
                  },
                  "directive": null,
                  "start": 1769,
                  "end": 1771
                }
              ],
              "start": 1759,
              "end": 1795
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1815,
                    "end": 1816
                  },
                  "directive": null,
                  "start": 1815,
                  "end": 1817
                },
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1844,
                    "end": 1845
                  },
                  "directive": null,
                  "start": 1844,
                  "end": 1846
                }
              ],
              "start": 1805,
              "end": 1870
            },
            "start": 1739,
            "end": 1870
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
                  "typeAnnotation": null,
                  "start": 1881,
                  "end": 1882
                },
                "init": {
                  "type": "LogicalExpression",
                  "left": {
                    "type": "LogicalExpression",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1885,
                      "end": 1886
                    },
                    "operator": "??",
                    "right": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "b",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1890,
                      "end": 1891
                    },
                    "start": 1885,
                    "end": 1891
                  },
                  "operator": "??",
                  "right": {
                    "type": "CallExpression",
                    "callee": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "u",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1895,
                      "end": 1896
                    },
                    "typeArguments": null,
                    "arguments": [
                      {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "a",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 1897,
                        "end": 1898
                      }
                    ],
                    "optional": false,
                    "start": 1895,
                    "end": 1899
                  },
                  "start": 1885,
                  "end": 1899
                },
                "definite": false,
                "start": 1881,
                "end": 1899
              }
            ],
            "declare": false,
            "start": 1875,
            "end": 1900
          }
        ],
        "start": 1733,
        "end": 1902
      },
      "expression": false,
      "start": 1682,
      "end": 1902
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f14",
        "optional": false,
        "typeAnnotation": null,
        "start": 1913,
        "end": 1916
      },
      "generator": false,
      "async": false,
      "declare": false,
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
              "type": "TSBooleanKeyword",
              "start": 1920,
              "end": 1927
            },
            "start": 1918,
            "end": 1927
          },
          "start": 1917,
          "end": 1927
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "z",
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
                    "value": 0,
                    "raw": "0",
                    "start": 1932,
                    "end": 1933
                  },
                  "start": 1932,
                  "end": 1933
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 1936,
                  "end": 1945
                }
              ],
              "start": 1932,
              "end": 1945
            },
            "start": 1930,
            "end": 1945
          },
          "start": 1929,
          "end": 1945
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "let",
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
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 0,
                            "raw": "0",
                            "start": 1960,
                            "end": 1961
                          },
                          "start": 1960,
                          "end": 1961
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 1964,
                            "end": 1965
                          },
                          "start": 1964,
                          "end": 1965
                        },
                        {
                          "type": "TSUndefinedKeyword",
                          "start": 1968,
                          "end": 1977
                        }
                      ],
                      "start": 1960,
                      "end": 1977
                    },
                    "start": 1958,
                    "end": 1977
                  },
                  "start": 1957,
                  "end": 1977
                },
                "init": null,
                "definite": false,
                "start": 1957,
                "end": 1977
              }
            ],
            "declare": false,
            "start": 1953,
            "end": 1978
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "LogicalExpression",
              "left": {
                "type": "LogicalExpression",
                "left": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1984,
                  "end": 1985
                },
                "operator": "||",
                "right": {
                  "type": "AssignmentExpression",
                  "operator": "=",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1990,
                    "end": 1991
                  },
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "z",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1994,
                    "end": 1995
                  },
                  "start": 1990,
                  "end": 1995
                },
                "start": 1984,
                "end": 1996
              },
              "operator": "??",
              "right": {
                "type": "AssignmentExpression",
                "operator": "=",
                "left": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "y",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2002,
                  "end": 2003
                },
                "right": {
                  "type": "Literal",
                  "value": 1,
                  "raw": "1",
                  "start": 2006,
                  "end": 2007
                },
                "start": 2002,
                "end": 2007
              },
              "start": 1983,
              "end": 2008
            },
            "directive": null,
            "start": 1983,
            "end": 2009
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "Identifier",
              "decorators": [],
              "name": "y",
              "optional": false,
              "typeAnnotation": null,
              "start": 2014,
              "end": 2015
            },
            "directive": null,
            "start": 2014,
            "end": 2016
          }
        ],
        "start": 1947,
        "end": 2039
      },
      "expression": false,
      "start": 1904,
      "end": 2039
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f15",
        "optional": false,
        "typeAnnotation": null,
        "start": 2084,
        "end": 2087
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 2091,
                    "end": 2093
                  },
                  "start": 2091,
                  "end": 2093
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 2096,
                  "end": 2105
                }
              ],
              "start": 2091,
              "end": 2105
            },
            "start": 2089,
            "end": 2105
          },
          "start": 2088,
          "end": 2105
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSLiteralType",
              "literal": {
                "type": "Literal",
                "value": true,
                "raw": "true",
                "start": 2110,
                "end": 2114
              },
              "start": 2110,
              "end": 2114
            },
            "start": 2108,
            "end": 2114
          },
          "start": 2107,
          "end": 2114
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "d",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
            "typeAnnotation": {
              "type": "TSBooleanKeyword",
              "start": 2119,
              "end": 2126
            },
            "start": 2117,
            "end": 2126
          },
          "start": 2116,
          "end": 2126
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "LogicalExpression",
                "left": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2139,
                  "end": 2140
                },
                "operator": "??",
                "right": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "b",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2144,
                  "end": 2145
                },
                "start": 2139,
                "end": 2145
              },
              "operator": "||",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "d",
                "optional": false,
                "typeAnnotation": null,
                "start": 2150,
                "end": 2151
              },
              "start": 2138,
              "end": 2151
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [],
              "start": 2153,
              "end": 2155
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2175,
                    "end": 2176
                  },
                  "directive": null,
                  "start": 2175,
                  "end": 2177
                }
              ],
              "start": 2165,
              "end": 2201
            },
            "start": 2134,
            "end": 2201
          }
        ],
        "start": 2128,
        "end": 2203
      },
      "expression": false,
      "start": 2075,
      "end": 2203
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f16",
        "optional": false,
        "typeAnnotation": null,
        "start": 2275,
        "end": 2278
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 2282,
                    "end": 2284
                  },
                  "start": 2282,
                  "end": 2284
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 2287,
                  "end": 2296
                }
              ],
              "start": 2282,
              "end": 2296
            },
            "start": 2280,
            "end": 2296
          },
          "start": 2279,
          "end": 2296
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "let",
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
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 0,
                            "raw": "0",
                            "start": 2311,
                            "end": 2312
                          },
                          "start": 2311,
                          "end": 2312
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 2315,
                            "end": 2316
                          },
                          "start": 2315,
                          "end": 2316
                        }
                      ],
                      "start": 2311,
                      "end": 2316
                    },
                    "start": 2309,
                    "end": 2316
                  },
                  "start": 2308,
                  "end": 2316
                },
                "init": {
                  "type": "Literal",
                  "value": 0,
                  "raw": "0",
                  "start": 2319,
                  "end": 2320
                },
                "definite": false,
                "start": 2308,
                "end": 2320
              }
            ],
            "declare": false,
            "start": 2304,
            "end": 2321
          },
          {
            "type": "IfStatement",
            "test": {
              "type": "ChainExpression",
              "expression": {
                "type": "MemberExpression",
                "object": {
                  "type": "LogicalExpression",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "a",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2331,
                    "end": 2332
                  },
                  "operator": "??",
                  "right": {
                    "type": "SequenceExpression",
                    "expressions": [
                      {
                        "type": "AssignmentExpression",
                        "operator": "=",
                        "left": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "b",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2337,
                          "end": 2338
                        },
                        "right": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 2341,
                          "end": 2342
                        },
                        "start": 2337,
                        "end": 2342
                      },
                      {
                        "type": "Literal",
                        "value": "",
                        "raw": "\"\"",
                        "start": 2344,
                        "end": 2346
                      }
                    ],
                    "start": 2337,
                    "end": 2346
                  },
                  "start": 2331,
                  "end": 2347
                },
                "property": {
                  "type": "AssignmentExpression",
                  "operator": "=",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "b",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2351,
                    "end": 2352
                  },
                  "right": {
                    "type": "Literal",
                    "value": 1,
                    "raw": "1",
                    "start": 2355,
                    "end": 2356
                  },
                  "start": 2351,
                  "end": 2356
                },
                "optional": true,
                "computed": true,
                "start": 2330,
                "end": 2357
              },
              "start": 2330,
              "end": 2357
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [],
              "start": 2359,
              "end": 2361
            },
            "alternate": {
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
                        "name": "one",
                        "optional": false,
                        "typeAnnotation": {
                          "type": "TSTypeAnnotation",
                          "typeAnnotation": {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": 1,
                              "raw": "1",
                              "start": 2392,
                              "end": 2393
                            },
                            "start": 2392,
                            "end": 2393
                          },
                          "start": 2390,
                          "end": 2393
                        },
                        "start": 2387,
                        "end": 2393
                      },
                      "init": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "b",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2396,
                        "end": 2397
                      },
                      "definite": false,
                      "start": 2387,
                      "end": 2397
                    }
                  ],
                  "declare": false,
                  "start": 2381,
                  "end": 2398
                }
              ],
              "start": 2371,
              "end": 2404
            },
            "start": 2326,
            "end": 2404
          }
        ],
        "start": 2298,
        "end": 2406
      },
      "expression": false,
      "start": 2266,
      "end": 2406
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f17",
        "optional": false,
        "typeAnnotation": null,
        "start": 2417,
        "end": 2420
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 2424,
                    "end": 2426
                  },
                  "start": 2424,
                  "end": 2426
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 2429,
                  "end": 2438
                }
              ],
              "start": 2424,
              "end": 2438
            },
            "start": 2422,
            "end": 2438
          },
          "start": 2421,
          "end": 2438
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "b",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 2443,
                    "end": 2445
                  },
                  "start": 2443,
                  "end": 2445
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 2448,
                  "end": 2457
                }
              ],
              "start": 2443,
              "end": 2457
            },
            "start": 2441,
            "end": 2457
          },
          "start": 2440,
          "end": 2457
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "ChainExpression",
              "expression": {
                "type": "CallExpression",
                "callee": {
                  "type": "MemberExpression",
                  "object": {
                    "type": "LogicalExpression",
                    "left": {
                      "type": "LogicalExpression",
                      "left": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "a",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2466,
                        "end": 2467
                      },
                      "operator": "??",
                      "right": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "b",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2471,
                        "end": 2472
                      },
                      "start": 2466,
                      "end": 2472
                    },
                    "operator": "??",
                    "right": {
                      "type": "CallExpression",
                      "callee": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "u",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 2476,
                        "end": 2477
                      },
                      "typeArguments": null,
                      "arguments": [
                        {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "a",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 2478,
                          "end": 2479
                        }
                      ],
                      "optional": false,
                      "start": 2476,
                      "end": 2480
                    },
                    "start": 2466,
                    "end": 2480
                  },
                  "property": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "valueOf",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2483,
                    "end": 2490
                  },
                  "optional": true,
                  "computed": false,
                  "start": 2465,
                  "end": 2490
                },
                "typeArguments": null,
                "arguments": [],
                "optional": false,
                "start": 2465,
                "end": 2492
              },
              "start": 2465,
              "end": 2492
            },
            "directive": null,
            "start": 2465,
            "end": 2493
          }
        ],
        "start": 2459,
        "end": 2495
      },
      "expression": false,
      "start": 2408,
      "end": 2495
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f18",
        "optional": false,
        "typeAnnotation": null,
        "start": 2546,
        "end": 2549
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Literal",
                "value": true,
                "raw": "true",
                "start": 2567,
                "end": 2571
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2578,
                    "end": 2579
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 2578,
                  "end": 2581
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 2585,
                  "end": 2589
                },
                "start": 2578,
                "end": 2589
              },
              "start": 2565,
              "end": 2590
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 2592,
              "end": 2594
            },
            "start": 2558,
            "end": 2594
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 2599,
                "end": 2600
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 2599,
              "end": 2602
            },
            "directive": null,
            "start": 2599,
            "end": 2603
          }
        ],
        "start": 2552,
        "end": 2620
      },
      "expression": false,
      "start": 2537,
      "end": 2620
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f19",
        "optional": false,
        "typeAnnotation": null,
        "start": 2631,
        "end": 2634
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Literal",
                "value": null,
                "raw": "null",
                "start": 2652,
                "end": 2656
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2663,
                    "end": 2664
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 2663,
                  "end": 2666
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 2670,
                  "end": 2674
                },
                "start": 2663,
                "end": 2674
              },
              "start": 2650,
              "end": 2675
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 2677,
              "end": 2679
            },
            "start": 2643,
            "end": 2679
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 2684,
                "end": 2685
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 2684,
              "end": 2687
            },
            "directive": null,
            "start": 2684,
            "end": 2688
          }
        ],
        "start": 2637,
        "end": 2705
      },
      "expression": false,
      "start": 2622,
      "end": 2705
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f20",
        "optional": false,
        "typeAnnotation": null,
        "start": 2716,
        "end": 2719
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "WhileStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "Literal",
                "value": false,
                "raw": "false",
                "start": 2737,
                "end": 2742
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "c",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 2749,
                    "end": 2750
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 2749,
                  "end": 2752
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 2756,
                  "end": 2760
                },
                "start": 2749,
                "end": 2760
              },
              "start": 2735,
              "end": 2761
            },
            "body": {
              "type": "BlockStatement",
              "body": [],
              "start": 2763,
              "end": 2765
            },
            "start": 2728,
            "end": 2765
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "c",
                "optional": false,
                "typeAnnotation": null,
                "start": 2770,
                "end": 2771
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 2770,
              "end": 2773
            },
            "directive": null,
            "start": 2770,
            "end": 2774
          }
        ],
        "start": 2722,
        "end": 2789
      },
      "expression": false,
      "start": 2707,
      "end": 2789
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f21",
        "optional": false,
        "typeAnnotation": null,
        "start": 2870,
        "end": 2873
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 2877,
                    "end": 2879
                  },
                  "start": 2877,
                  "end": 2879
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 2882,
                  "end": 2891
                }
              ],
              "start": 2877,
              "end": 2891
            },
            "start": 2875,
            "end": 2891
          },
          "start": 2874,
          "end": 2891
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "let",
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
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 0,
                            "raw": "0",
                            "start": 2906,
                            "end": 2907
                          },
                          "start": 2906,
                          "end": 2907
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 2910,
                            "end": 2911
                          },
                          "start": 2910,
                          "end": 2911
                        }
                      ],
                      "start": 2906,
                      "end": 2911
                    },
                    "start": 2904,
                    "end": 2911
                  },
                  "start": 2903,
                  "end": 2911
                },
                "init": {
                  "type": "Literal",
                  "value": 0,
                  "raw": "0",
                  "start": 2914,
                  "end": 2915
                },
                "definite": false,
                "start": 2903,
                "end": 2915
              }
            ],
            "declare": false,
            "start": 2899,
            "end": 2916
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "LogicalExpression",
              "left": {
                "type": "ChainExpression",
                "expression": {
                  "type": "MemberExpression",
                  "object": {
                    "type": "LogicalExpression",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2922,
                      "end": 2923
                    },
                    "operator": "??",
                    "right": {
                      "type": "SequenceExpression",
                      "expressions": [
                        {
                          "type": "AssignmentExpression",
                          "operator": "=",
                          "left": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "b",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 2928,
                            "end": 2929
                          },
                          "right": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 2932,
                            "end": 2933
                          },
                          "start": 2928,
                          "end": 2933
                        },
                        {
                          "type": "Literal",
                          "value": "",
                          "raw": "\"\"",
                          "start": 2935,
                          "end": 2937
                        }
                      ],
                      "start": 2928,
                      "end": 2937
                    },
                    "start": 2922,
                    "end": 2938
                  },
                  "property": {
                    "type": "AssignmentExpression",
                    "operator": "=",
                    "left": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "b",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2942,
                      "end": 2943
                    },
                    "right": {
                      "type": "Literal",
                      "value": 1,
                      "raw": "1",
                      "start": 2946,
                      "end": 2947
                    },
                    "start": 2942,
                    "end": 2947
                  },
                  "optional": true,
                  "computed": true,
                  "start": 2921,
                  "end": 2948
                },
                "start": 2921,
                "end": 2948
              },
              "operator": "??",
              "right": {
                "type": "Literal",
                "value": false,
                "raw": "false",
                "start": 2952,
                "end": 2957
              },
              "start": 2921,
              "end": 2957
            },
            "directive": null,
            "start": 2921,
            "end": 2958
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
                        "value": 1,
                        "raw": "1",
                        "start": 2974,
                        "end": 2975
                      },
                      "start": 2974,
                      "end": 2975
                    },
                    "start": 2972,
                    "end": 2975
                  },
                  "start": 2969,
                  "end": 2975
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "b",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2978,
                  "end": 2979
                },
                "definite": false,
                "start": 2969,
                "end": 2979
              }
            ],
            "declare": false,
            "start": 2963,
            "end": 2980
          }
        ],
        "start": 2893,
        "end": 2982
      },
      "expression": false,
      "start": 2861,
      "end": 2982
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f22",
        "optional": false,
        "typeAnnotation": null,
        "start": 2993,
        "end": 2996
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "a",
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
                    "value": "",
                    "raw": "\"\"",
                    "start": 3000,
                    "end": 3002
                  },
                  "start": 3000,
                  "end": 3002
                },
                {
                  "type": "TSUndefinedKeyword",
                  "start": 3005,
                  "end": 3014
                }
              ],
              "start": 3000,
              "end": 3014
            },
            "start": 2998,
            "end": 3014
          },
          "start": 2997,
          "end": 3014
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "VariableDeclaration",
            "kind": "let",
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
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 0,
                            "raw": "0",
                            "start": 3029,
                            "end": 3030
                          },
                          "start": 3029,
                          "end": 3030
                        },
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 3033,
                            "end": 3034
                          },
                          "start": 3033,
                          "end": 3034
                        }
                      ],
                      "start": 3029,
                      "end": 3034
                    },
                    "start": 3027,
                    "end": 3034
                  },
                  "start": 3026,
                  "end": 3034
                },
                "init": {
                  "type": "Literal",
                  "value": 0,
                  "raw": "0",
                  "start": 3037,
                  "end": 3038
                },
                "definite": false,
                "start": 3026,
                "end": 3038
              }
            ],
            "declare": false,
            "start": 3022,
            "end": 3039
          },
          {
            "type": "ExpressionStatement",
            "expression": {
              "type": "LogicalExpression",
              "left": {
                "type": "ChainExpression",
                "expression": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "MemberExpression",
                    "object": {
                      "type": "LogicalExpression",
                      "left": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "a",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3045,
                        "end": 3046
                      },
                      "operator": "??",
                      "right": {
                        "type": "SequenceExpression",
                        "expressions": [
                          {
                            "type": "AssignmentExpression",
                            "operator": "=",
                            "left": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "b",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 3051,
                              "end": 3052
                            },
                            "right": {
                              "type": "Literal",
                              "value": 1,
                              "raw": "1",
                              "start": 3055,
                              "end": 3056
                            },
                            "start": 3051,
                            "end": 3056
                          },
                          {
                            "type": "Literal",
                            "value": "",
                            "raw": "\"\"",
                            "start": 3058,
                            "end": 3060
                          }
                        ],
                        "start": 3051,
                        "end": 3060
                      },
                      "start": 3045,
                      "end": 3061
                    },
                    "property": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "charAt",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3064,
                      "end": 3070
                    },
                    "optional": true,
                    "computed": false,
                    "start": 3044,
                    "end": 3070
                  },
                  "typeArguments": null,
                  "arguments": [
                    {
                      "type": "AssignmentExpression",
                      "operator": "=",
                      "left": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "b",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3071,
                        "end": 3072
                      },
                      "right": {
                        "type": "Literal",
                        "value": 1,
                        "raw": "1",
                        "start": 3075,
                        "end": 3076
                      },
                      "start": 3071,
                      "end": 3076
                    }
                  ],
                  "optional": false,
                  "start": 3044,
                  "end": 3077
                },
                "start": 3044,
                "end": 3077
              },
              "operator": "??",
              "right": {
                "type": "Literal",
                "value": false,
                "raw": "false",
                "start": 3081,
                "end": 3086
              },
              "start": 3044,
              "end": 3086
            },
            "directive": null,
            "start": 3044,
            "end": 3087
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
                        "value": 1,
                        "raw": "1",
                        "start": 3103,
                        "end": 3104
                      },
                      "start": 3103,
                      "end": 3104
                    },
                    "start": 3101,
                    "end": 3104
                  },
                  "start": 3098,
                  "end": 3104
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "b",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3107,
                  "end": 3108
                },
                "definite": false,
                "start": 3098,
                "end": 3108
              }
            ],
            "declare": false,
            "start": 3092,
            "end": 3109
          }
        ],
        "start": 3016,
        "end": 3111
      },
      "expression": false,
      "start": 2984,
      "end": 3111
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f23",
        "optional": false,
        "typeAnnotation": null,
        "start": 3122,
        "end": 3125
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "u",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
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
                        "name": "tag",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3131,
                        "end": 3134
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "",
                            "raw": "\"\"",
                            "start": 3136,
                            "end": 3138
                          },
                          "start": 3136,
                          "end": 3138
                        },
                        "start": 3134,
                        "end": 3138
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 3131,
                      "end": 3139
                    },
                    {
                      "type": "TSPropertySignature",
                      "computed": false,
                      "optional": false,
                      "readonly": false,
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "empty",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3140,
                        "end": 3145
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 3147,
                            "end": 3148
                          },
                          "start": 3147,
                          "end": 3148
                        },
                        "start": 3145,
                        "end": 3148
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 3140,
                      "end": 3148
                    }
                  ],
                  "start": 3129,
                  "end": 3150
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
                        "name": "tag",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3155,
                        "end": 3158
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "ok",
                            "raw": "\"ok\"",
                            "start": 3160,
                            "end": 3164
                          },
                          "start": 3160,
                          "end": 3164
                        },
                        "start": 3158,
                        "end": 3164
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 3155,
                      "end": 3164
                    }
                  ],
                  "start": 3153,
                  "end": 3166
                }
              ],
              "start": 3129,
              "end": 3166
            },
            "start": 3127,
            "end": 3166
          },
          "start": 3126,
          "end": 3166
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "MemberExpression",
                "object": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "u",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3179,
                  "end": 3180
                },
                "property": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "tag",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3181,
                  "end": 3184
                },
                "optional": false,
                "computed": false,
                "start": 3179,
                "end": 3184
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "Literal",
                  "value": false,
                  "raw": "false",
                  "start": 3190,
                  "end": 3195
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 3199,
                  "end": 3203
                },
                "start": 3190,
                "end": 3203
              },
              "start": 3178,
              "end": 3204
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [],
              "start": 3206,
              "end": 3208
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "MemberExpression",
                    "object": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "u",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3224,
                      "end": 3225
                    },
                    "property": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "empty",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3226,
                      "end": 3231
                    },
                    "optional": false,
                    "computed": false,
                    "start": 3224,
                    "end": 3231
                  },
                  "directive": null,
                  "start": 3224,
                  "end": 3232
                }
              ],
              "start": 3214,
              "end": 3238
            },
            "start": 3174,
            "end": 3238
          }
        ],
        "start": 3168,
        "end": 3240
      },
      "expression": false,
      "start": 3113,
      "end": 3240
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "f24",
        "optional": false,
        "typeAnnotation": null,
        "start": 3251,
        "end": 3254
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "u",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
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
                        "name": "tag",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3260,
                        "end": 3263
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "",
                            "raw": "\"\"",
                            "start": 3265,
                            "end": 3267
                          },
                          "start": 3265,
                          "end": 3267
                        },
                        "start": 3263,
                        "end": 3267
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 3260,
                      "end": 3268
                    },
                    {
                      "type": "TSPropertySignature",
                      "computed": false,
                      "optional": false,
                      "readonly": false,
                      "key": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "empty",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3269,
                        "end": 3274
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": 1,
                            "raw": "1",
                            "start": 3276,
                            "end": 3277
                          },
                          "start": 3276,
                          "end": 3277
                        },
                        "start": 3274,
                        "end": 3277
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 3269,
                      "end": 3277
                    }
                  ],
                  "start": 3258,
                  "end": 3279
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
                        "name": "tag",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 3284,
                        "end": 3287
                      },
                      "typeAnnotation": {
                        "type": "TSTypeAnnotation",
                        "typeAnnotation": {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "ok",
                            "raw": "\"ok\"",
                            "start": 3289,
                            "end": 3293
                          },
                          "start": 3289,
                          "end": 3293
                        },
                        "start": 3287,
                        "end": 3293
                      },
                      "accessibility": null,
                      "static": false,
                      "start": 3284,
                      "end": 3293
                    }
                  ],
                  "start": 3282,
                  "end": 3295
                }
              ],
              "start": 3258,
              "end": 3295
            },
            "start": 3256,
            "end": 3295
          },
          "start": 3255,
          "end": 3295
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "IfStatement",
            "test": {
              "type": "LogicalExpression",
              "left": {
                "type": "TSNonNullExpression",
                "expression": {
                  "type": "MemberExpression",
                  "object": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "u",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3307,
                    "end": 3308
                  },
                  "property": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "tag",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3309,
                    "end": 3312
                  },
                  "optional": false,
                  "computed": false,
                  "start": 3307,
                  "end": 3312
                },
                "start": 3307,
                "end": 3313
              },
              "operator": "??",
              "right": {
                "type": "LogicalExpression",
                "left": {
                  "type": "Literal",
                  "value": false,
                  "raw": "false",
                  "start": 3318,
                  "end": 3323
                },
                "operator": "||",
                "right": {
                  "type": "Literal",
                  "value": true,
                  "raw": "true",
                  "start": 3327,
                  "end": 3331
                },
                "start": 3318,
                "end": 3331
              },
              "start": 3307,
              "end": 3332
            },
            "consequent": {
              "type": "BlockStatement",
              "body": [],
              "start": 3334,
              "end": 3336
            },
            "alternate": {
              "type": "BlockStatement",
              "body": [
                {
                  "type": "ExpressionStatement",
                  "expression": {
                    "type": "MemberExpression",
                    "object": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "u",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3352,
                      "end": 3353
                    },
                    "property": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "empty",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3354,
                      "end": 3359
                    },
                    "optional": false,
                    "computed": false,
                    "start": 3352,
                    "end": 3359
                  },
                  "directive": null,
                  "start": 3352,
                  "end": 3360
                }
              ],
              "start": 3342,
              "end": 3366
            },
            "start": 3303,
            "end": 3366
          }
        ],
        "start": 3297,
        "end": 3368
      },
      "expression": false,
      "start": 3242,
      "end": 3368
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 3368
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
    "value": "c",
    "start": 17,
    "end": 18
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 18,
    "end": 19
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 19,
    "end": 20
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 20,
    "end": 21
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 22,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 29,
    "end": 30
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 31,
    "end": 38
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 39,
    "end": 47
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 48,
    "end": 49
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 49,
    "end": 50
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 50,
    "end": 51
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 51,
    "end": 52
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 53,
    "end": 60
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 61,
    "end": 62
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 63,
    "end": 72
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 72,
    "end": 73
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 74,
    "end": 81
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 82,
    "end": 90
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 91,
    "end": 92
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 92,
    "end": 93
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 93,
    "end": 94
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 94,
    "end": 95
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 96,
    "end": 105
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 105,
    "end": 106
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 106,
    "end": 107
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 108,
    "end": 115
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 115,
    "end": 116
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 175,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "f1",
    "start": 184,
    "end": 186
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 186,
    "end": 187
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 187,
    "end": 188
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 189,
    "end": 190
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 195,
    "end": 200
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 201,
    "end": 202
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 202,
    "end": 203
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 203,
    "end": 204
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 204,
    "end": 205
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 206,
    "end": 208
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 209,
    "end": 210
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 210,
    "end": 211
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 211,
    "end": 212
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 212,
    "end": 213
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 214,
    "end": 216
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 217,
    "end": 221
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 221,
    "end": 222
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 222,
    "end": 223
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 224,
    "end": 225
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 225,
    "end": 226
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 231,
    "end": 232
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 232,
    "end": 233
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 233,
    "end": 234
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 234,
    "end": 235
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 249,
    "end": 250
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 252,
    "end": 260
  },
  {
    "type": "Identifier",
    "value": "f2",
    "start": 261,
    "end": 263
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 263,
    "end": 264
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 264,
    "end": 265
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 265,
    "end": 266
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 267,
    "end": 269
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 270,
    "end": 271
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 272,
    "end": 281
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 281,
    "end": 282
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 283,
    "end": 284
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 284,
    "end": 285
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 286,
    "end": 293
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 293,
    "end": 294
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 295,
    "end": 296
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 301,
    "end": 303
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 304,
    "end": 305
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 305,
    "end": 306
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 307,
    "end": 309
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 310,
    "end": 311
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 311,
    "end": 312
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 313,
    "end": 314
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 314,
    "end": 315
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 316,
    "end": 320
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 321,
    "end": 322
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 331,
    "end": 336
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 337,
    "end": 338
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 338,
    "end": 339
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 340,
    "end": 349
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 350,
    "end": 351
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 352,
    "end": 353
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 353,
    "end": 354
  },
  {
    "type": "Punctuator",
    "value": "}",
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
    "value": "function",
    "start": 424,
    "end": 432
  },
  {
    "type": "Identifier",
    "value": "f3",
    "start": 433,
    "end": 435
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 435,
    "end": 436
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 436,
    "end": 437
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 437,
    "end": 438
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 439,
    "end": 446
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 447,
    "end": 448
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 449,
    "end": 458
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 458,
    "end": 459
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 460,
    "end": 461
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 461,
    "end": 462
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 463,
    "end": 470
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 470,
    "end": 471
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 472,
    "end": 473
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 478,
    "end": 480
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 481,
    "end": 482
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 482,
    "end": 483
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 484,
    "end": 486
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 487,
    "end": 488
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 488,
    "end": 489
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 490,
    "end": 491
  },
  {
    "type": "Identifier",
    "value": "a",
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
    "start": 530,
    "end": 531
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 536,
    "end": 540
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 541,
    "end": 542
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 551,
    "end": 552
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 552,
    "end": 553
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 579,
    "end": 580
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 581,
    "end": 582
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 584,
    "end": 592
  },
  {
    "type": "Identifier",
    "value": "f4",
    "start": 593,
    "end": 595
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 595,
    "end": 596
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 596,
    "end": 597
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 597,
    "end": 598
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 599,
    "end": 605
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 606,
    "end": 607
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 608,
    "end": 614
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 615,
    "end": 616
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 617,
    "end": 626
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 626,
    "end": 627
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 628,
    "end": 629
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 634,
    "end": 636
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 637,
    "end": 638
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 638,
    "end": 639
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 640,
    "end": 642
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 643,
    "end": 644
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 644,
    "end": 645
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 645,
    "end": 646
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 646,
    "end": 647
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 648,
    "end": 650
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 651,
    "end": 655
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 655,
    "end": 656
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 656,
    "end": 657
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 658,
    "end": 659
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 668,
    "end": 669
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 669,
    "end": 670
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 706,
    "end": 707
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 712,
    "end": 716
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 717,
    "end": 718
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 727,
    "end": 728
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 728,
    "end": 729
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 753,
    "end": 754
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 755,
    "end": 756
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 758,
    "end": 766
  },
  {
    "type": "Identifier",
    "value": "f5",
    "start": 767,
    "end": 769
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 769,
    "end": 770
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 770,
    "end": 771
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 771,
    "end": 772
  },
  {
    "type": "Identifier",
    "value": "object",
    "start": 773,
    "end": 779
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 780,
    "end": 781
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 782,
    "end": 791
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 791,
    "end": 792
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 793,
    "end": 794
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 794,
    "end": 795
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 796,
    "end": 803
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 803,
    "end": 804
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 805,
    "end": 806
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 811,
    "end": 813
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 814,
    "end": 815
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 815,
    "end": 816
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 817,
    "end": 819
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 820,
    "end": 821
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 821,
    "end": 822
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 823,
    "end": 824
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 824,
    "end": 825
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 830,
    "end": 834
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 835,
    "end": 836
  },
  {
    "type": "Identifier",
    "value": "a",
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
    "value": "const",
    "start": 869,
    "end": 874
  },
  {
    "type": "Identifier",
    "value": "r",
    "start": 875,
    "end": 876
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 876,
    "end": 877
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 878,
    "end": 883
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 884,
    "end": 885
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 886,
    "end": 887
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 887,
    "end": 888
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 942,
    "end": 943
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 944,
    "end": 945
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 947,
    "end": 955
  },
  {
    "type": "Identifier",
    "value": "f6",
    "start": 956,
    "end": 958
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 958,
    "end": 959
  },
  {
    "type": "Identifier",
    "value": "o",
    "start": 959,
    "end": 960
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 960,
    "end": 961
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 962,
    "end": 963
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 964,
    "end": 965
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 965,
    "end": 966
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 966,
    "end": 967
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 968,
    "end": 974
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 975,
    "end": 976
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 976,
    "end": 977
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 978,
    "end": 979
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 979,
    "end": 980
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 981,
    "end": 988
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 988,
    "end": 989
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 990,
    "end": 991
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 996,
    "end": 998
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 999,
    "end": 1000
  },
  {
    "type": "Identifier",
    "value": "o",
    "start": 1000,
    "end": 1001
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1001,
    "end": 1002
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 1002,
    "end": 1003
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1004,
    "end": 1006
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1007,
    "end": 1008
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1008,
    "end": 1009
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1010,
    "end": 1011
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1011,
    "end": 1012
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 1017,
    "end": 1021
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1022,
    "end": 1023
  },
  {
    "type": "Identifier",
    "value": "o",
    "start": 1032,
    "end": 1033
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1033,
    "end": 1034
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 1034,
    "end": 1035
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1035,
    "end": 1036
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1063,
    "end": 1064
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1065,
    "end": 1066
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1068,
    "end": 1076
  },
  {
    "type": "Identifier",
    "value": "f7",
    "start": 1077,
    "end": 1079
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1079,
    "end": 1080
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1080,
    "end": 1081
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1081,
    "end": 1082
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 1083,
    "end": 1085
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1086,
    "end": 1087
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1088,
    "end": 1095
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1096,
    "end": 1097
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1098,
    "end": 1107
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1107,
    "end": 1108
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1109,
    "end": 1110
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1110,
    "end": 1111
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1112,
    "end": 1119
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1119,
    "end": 1120
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1121,
    "end": 1122
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1127,
    "end": 1129
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1130,
    "end": 1131
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1131,
    "end": 1132
  },
  {
    "type": "Punctuator",
    "value": "??=",
    "start": 1133,
    "end": 1136
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1137,
    "end": 1138
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1138,
    "end": 1139
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1140,
    "end": 1141
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1150,
    "end": 1151
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1151,
    "end": 1152
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1173,
    "end": 1174
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 1179,
    "end": 1183
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1184,
    "end": 1185
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1194,
    "end": 1195
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1195,
    "end": 1196
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1215,
    "end": 1216
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1217,
    "end": 1218
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1246,
    "end": 1254
  },
  {
    "type": "Identifier",
    "value": "f8",
    "start": 1255,
    "end": 1257
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1257,
    "end": 1258
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1258,
    "end": 1259
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1260,
    "end": 1261
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 1266,
    "end": 1271
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1272,
    "end": 1273
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1273,
    "end": 1277
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1278,
    "end": 1280
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1281,
    "end": 1282
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1282,
    "end": 1283
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1283,
    "end": 1284
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1284,
    "end": 1285
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1286,
    "end": 1288
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1289,
    "end": 1293
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1293,
    "end": 1294
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1294,
    "end": 1295
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1296,
    "end": 1297
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1297,
    "end": 1298
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1303,
    "end": 1304
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1304,
    "end": 1305
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1305,
    "end": 1306
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1306,
    "end": 1307
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1323,
    "end": 1324
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1326,
    "end": 1334
  },
  {
    "type": "Identifier",
    "value": "f9",
    "start": 1335,
    "end": 1337
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1337,
    "end": 1338
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1338,
    "end": 1339
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1340,
    "end": 1341
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 1346,
    "end": 1351
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1352,
    "end": 1353
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1353,
    "end": 1358
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1359,
    "end": 1361
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1362,
    "end": 1363
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1363,
    "end": 1364
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1364,
    "end": 1365
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1365,
    "end": 1366
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1367,
    "end": 1369
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1370,
    "end": 1374
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1374,
    "end": 1375
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1375,
    "end": 1376
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1377,
    "end": 1378
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1378,
    "end": 1379
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1384,
    "end": 1385
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1385,
    "end": 1386
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1386,
    "end": 1387
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1387,
    "end": 1388
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1402,
    "end": 1403
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1405,
    "end": 1413
  },
  {
    "type": "Identifier",
    "value": "f10",
    "start": 1414,
    "end": 1417
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1417,
    "end": 1418
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1418,
    "end": 1419
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1420,
    "end": 1421
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 1426,
    "end": 1431
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1432,
    "end": 1433
  },
  {
    "type": "Null",
    "value": "null",
    "start": 1433,
    "end": 1437
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1438,
    "end": 1440
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1441,
    "end": 1442
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1442,
    "end": 1443
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1443,
    "end": 1444
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1444,
    "end": 1445
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1446,
    "end": 1448
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1449,
    "end": 1453
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1453,
    "end": 1454
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1454,
    "end": 1455
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1456,
    "end": 1457
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1457,
    "end": 1458
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1463,
    "end": 1464
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1464,
    "end": 1465
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1465,
    "end": 1466
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1466,
    "end": 1467
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1483,
    "end": 1484
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1512,
    "end": 1520
  },
  {
    "type": "Identifier",
    "value": "f11",
    "start": 1521,
    "end": 1524
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1524,
    "end": 1525
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1525,
    "end": 1526
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1527,
    "end": 1528
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 1533,
    "end": 1538
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1539,
    "end": 1540
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1540,
    "end": 1541
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1541,
    "end": 1542
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1542,
    "end": 1543
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1543,
    "end": 1544
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1545,
    "end": 1547
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1548,
    "end": 1549
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1549,
    "end": 1550
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1551,
    "end": 1553
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1554,
    "end": 1555
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1555,
    "end": 1556
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1556,
    "end": 1557
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1557,
    "end": 1558
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1559,
    "end": 1561
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1562,
    "end": 1566
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1566,
    "end": 1567
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1567,
    "end": 1568
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1569,
    "end": 1570
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1570,
    "end": 1571
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1576,
    "end": 1577
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1577,
    "end": 1578
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1578,
    "end": 1579
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1579,
    "end": 1580
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1594,
    "end": 1595
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1597,
    "end": 1605
  },
  {
    "type": "Identifier",
    "value": "f12",
    "start": 1606,
    "end": 1609
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1609,
    "end": 1610
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1610,
    "end": 1611
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1612,
    "end": 1613
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 1618,
    "end": 1623
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1624,
    "end": 1625
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 1625,
    "end": 1626
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1626,
    "end": 1627
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1627,
    "end": 1628
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1629,
    "end": 1631
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 1632,
    "end": 1633
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1633,
    "end": 1634
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1634,
    "end": 1635
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1636,
    "end": 1638
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1639,
    "end": 1640
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1640,
    "end": 1641
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1641,
    "end": 1642
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1642,
    "end": 1643
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1644,
    "end": 1646
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1647,
    "end": 1651
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1651,
    "end": 1652
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1652,
    "end": 1653
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1654,
    "end": 1655
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1655,
    "end": 1656
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 1661,
    "end": 1662
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1662,
    "end": 1663
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1663,
    "end": 1664
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1664,
    "end": 1665
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1679,
    "end": 1680
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1682,
    "end": 1690
  },
  {
    "type": "Identifier",
    "value": "f13",
    "start": 1691,
    "end": 1694
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1694,
    "end": 1695
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1695,
    "end": 1696
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1696,
    "end": 1697
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 1698,
    "end": 1700
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1701,
    "end": 1702
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1703,
    "end": 1712
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1712,
    "end": 1713
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1714,
    "end": 1715
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1715,
    "end": 1716
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 1717,
    "end": 1719
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1720,
    "end": 1721
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1722,
    "end": 1731
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1731,
    "end": 1732
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1733,
    "end": 1734
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 1739,
    "end": 1741
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1742,
    "end": 1743
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1743,
    "end": 1744
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1745,
    "end": 1747
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1748,
    "end": 1749
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1750,
    "end": 1752
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 1753,
    "end": 1754
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1754,
    "end": 1755
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1755,
    "end": 1756
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1756,
    "end": 1757
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1757,
    "end": 1758
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1759,
    "end": 1760
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1769,
    "end": 1770
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1770,
    "end": 1771
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1794,
    "end": 1795
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 1800,
    "end": 1804
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1805,
    "end": 1806
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1815,
    "end": 1816
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1816,
    "end": 1817
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1844,
    "end": 1845
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1845,
    "end": 1846
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1869,
    "end": 1870
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1875,
    "end": 1880
  },
  {
    "type": "Identifier",
    "value": "r",
    "start": 1881,
    "end": 1882
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1883,
    "end": 1884
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1885,
    "end": 1886
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1887,
    "end": 1889
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1890,
    "end": 1891
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1892,
    "end": 1894
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 1895,
    "end": 1896
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1896,
    "end": 1897
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1897,
    "end": 1898
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1898,
    "end": 1899
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1899,
    "end": 1900
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1901,
    "end": 1902
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 1904,
    "end": 1912
  },
  {
    "type": "Identifier",
    "value": "f14",
    "start": 1913,
    "end": 1916
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1916,
    "end": 1917
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1917,
    "end": 1918
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1918,
    "end": 1919
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 1920,
    "end": 1927
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1927,
    "end": 1928
  },
  {
    "type": "Identifier",
    "value": "z",
    "start": 1929,
    "end": 1930
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1930,
    "end": 1931
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1932,
    "end": 1933
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1934,
    "end": 1935
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1936,
    "end": 1945
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1945,
    "end": 1946
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1947,
    "end": 1948
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 1953,
    "end": 1956
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 1957,
    "end": 1958
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1958,
    "end": 1959
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 1960,
    "end": 1961
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1962,
    "end": 1963
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1964,
    "end": 1965
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1966,
    "end": 1967
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1968,
    "end": 1977
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1977,
    "end": 1978
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1983,
    "end": 1984
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 1984,
    "end": 1985
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 1986,
    "end": 1988
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1989,
    "end": 1990
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 1990,
    "end": 1991
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1992,
    "end": 1993
  },
  {
    "type": "Identifier",
    "value": "z",
    "start": 1994,
    "end": 1995
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1995,
    "end": 1996
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1996,
    "end": 1997
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 1998,
    "end": 2000
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2001,
    "end": 2002
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 2002,
    "end": 2003
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2004,
    "end": 2005
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2006,
    "end": 2007
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2007,
    "end": 2008
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2008,
    "end": 2009
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 2014,
    "end": 2015
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2015,
    "end": 2016
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2038,
    "end": 2039
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2075,
    "end": 2083
  },
  {
    "type": "Identifier",
    "value": "f15",
    "start": 2084,
    "end": 2087
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2087,
    "end": 2088
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2088,
    "end": 2089
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2089,
    "end": 2090
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 2091,
    "end": 2093
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2094,
    "end": 2095
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 2096,
    "end": 2105
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2105,
    "end": 2106
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2107,
    "end": 2108
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2108,
    "end": 2109
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2110,
    "end": 2114
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2114,
    "end": 2115
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 2116,
    "end": 2117
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2117,
    "end": 2118
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 2119,
    "end": 2126
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2126,
    "end": 2127
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2128,
    "end": 2129
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 2134,
    "end": 2136
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2137,
    "end": 2138
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2138,
    "end": 2139
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2139,
    "end": 2140
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2141,
    "end": 2143
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2144,
    "end": 2145
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2145,
    "end": 2146
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 2147,
    "end": 2149
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 2150,
    "end": 2151
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2151,
    "end": 2152
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2153,
    "end": 2154
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2154,
    "end": 2155
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 2160,
    "end": 2164
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2165,
    "end": 2166
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2175,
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
    "start": 2200,
    "end": 2201
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2202,
    "end": 2203
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2266,
    "end": 2274
  },
  {
    "type": "Identifier",
    "value": "f16",
    "start": 2275,
    "end": 2278
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2278,
    "end": 2279
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2279,
    "end": 2280
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2280,
    "end": 2281
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 2282,
    "end": 2284
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2285,
    "end": 2286
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 2287,
    "end": 2296
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2296,
    "end": 2297
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2298,
    "end": 2299
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 2304,
    "end": 2307
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2308,
    "end": 2309
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2309,
    "end": 2310
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 2311,
    "end": 2312
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2313,
    "end": 2314
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2315,
    "end": 2316
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2317,
    "end": 2318
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 2319,
    "end": 2320
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2320,
    "end": 2321
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 2326,
    "end": 2328
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2329,
    "end": 2330
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2330,
    "end": 2331
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2331,
    "end": 2332
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2333,
    "end": 2335
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2336,
    "end": 2337
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2337,
    "end": 2338
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2339,
    "end": 2340
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2341,
    "end": 2342
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2342,
    "end": 2343
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 2344,
    "end": 2346
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2346,
    "end": 2347
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2347,
    "end": 2348
  },
  {
    "type": "Punctuator",
    "value": "?.",
    "start": 2348,
    "end": 2350
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2350,
    "end": 2351
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2351,
    "end": 2352
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2353,
    "end": 2354
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2355,
    "end": 2356
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2356,
    "end": 2357
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2357,
    "end": 2358
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2359,
    "end": 2360
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2360,
    "end": 2361
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 2366,
    "end": 2370
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2371,
    "end": 2372
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2381,
    "end": 2386
  },
  {
    "type": "Identifier",
    "value": "one",
    "start": 2387,
    "end": 2390
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2390,
    "end": 2391
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2392,
    "end": 2393
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2394,
    "end": 2395
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2396,
    "end": 2397
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2397,
    "end": 2398
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2403,
    "end": 2404
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2405,
    "end": 2406
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2408,
    "end": 2416
  },
  {
    "type": "Identifier",
    "value": "f17",
    "start": 2417,
    "end": 2420
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2420,
    "end": 2421
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2421,
    "end": 2422
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2422,
    "end": 2423
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 2424,
    "end": 2426
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2427,
    "end": 2428
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 2429,
    "end": 2438
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2438,
    "end": 2439
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2440,
    "end": 2441
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2441,
    "end": 2442
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 2443,
    "end": 2445
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2446,
    "end": 2447
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 2448,
    "end": 2457
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2457,
    "end": 2458
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2459,
    "end": 2460
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2465,
    "end": 2466
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2466,
    "end": 2467
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2468,
    "end": 2470
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2471,
    "end": 2472
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2473,
    "end": 2475
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 2476,
    "end": 2477
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2477,
    "end": 2478
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2478,
    "end": 2479
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2479,
    "end": 2480
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2480,
    "end": 2481
  },
  {
    "type": "Punctuator",
    "value": "?.",
    "start": 2481,
    "end": 2483
  },
  {
    "type": "Identifier",
    "value": "valueOf",
    "start": 2483,
    "end": 2490
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2490,
    "end": 2491
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2491,
    "end": 2492
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2492,
    "end": 2493
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2494,
    "end": 2495
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2537,
    "end": 2545
  },
  {
    "type": "Identifier",
    "value": "f18",
    "start": 2546,
    "end": 2549
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2549,
    "end": 2550
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2550,
    "end": 2551
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2552,
    "end": 2553
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 2558,
    "end": 2563
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2564,
    "end": 2565
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2565,
    "end": 2566
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2566,
    "end": 2567
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2567,
    "end": 2571
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2571,
    "end": 2572
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2572,
    "end": 2573
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2574,
    "end": 2576
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2577,
    "end": 2578
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2578,
    "end": 2579
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2579,
    "end": 2580
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2580,
    "end": 2581
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 2582,
    "end": 2584
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2585,
    "end": 2589
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2589,
    "end": 2590
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2590,
    "end": 2591
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2592,
    "end": 2593
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2593,
    "end": 2594
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2599,
    "end": 2600
  },
  {
    "type": "Punctuator",
    "value": "(",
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
    "type": "Punctuator",
    "value": "}",
    "start": 2619,
    "end": 2620
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2622,
    "end": 2630
  },
  {
    "type": "Identifier",
    "value": "f19",
    "start": 2631,
    "end": 2634
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2634,
    "end": 2635
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2635,
    "end": 2636
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2637,
    "end": 2638
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 2643,
    "end": 2648
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2649,
    "end": 2650
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2650,
    "end": 2651
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2651,
    "end": 2652
  },
  {
    "type": "Null",
    "value": "null",
    "start": 2652,
    "end": 2656
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2656,
    "end": 2657
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2657,
    "end": 2658
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2659,
    "end": 2661
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2662,
    "end": 2663
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2663,
    "end": 2664
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2664,
    "end": 2665
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2665,
    "end": 2666
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 2667,
    "end": 2669
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2670,
    "end": 2674
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2674,
    "end": 2675
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2675,
    "end": 2676
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2677,
    "end": 2678
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2678,
    "end": 2679
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2684,
    "end": 2685
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2685,
    "end": 2686
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2686,
    "end": 2687
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2687,
    "end": 2688
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2704,
    "end": 2705
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2707,
    "end": 2715
  },
  {
    "type": "Identifier",
    "value": "f20",
    "start": 2716,
    "end": 2719
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2719,
    "end": 2720
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2720,
    "end": 2721
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2722,
    "end": 2723
  },
  {
    "type": "Keyword",
    "value": "while",
    "start": 2728,
    "end": 2733
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2734,
    "end": 2735
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2735,
    "end": 2736
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2736,
    "end": 2737
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 2737,
    "end": 2742
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2742,
    "end": 2743
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2743,
    "end": 2744
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2745,
    "end": 2747
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2748,
    "end": 2749
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2749,
    "end": 2750
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2750,
    "end": 2751
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2751,
    "end": 2752
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 2753,
    "end": 2755
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 2756,
    "end": 2760
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2760,
    "end": 2761
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2761,
    "end": 2762
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2763,
    "end": 2764
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2764,
    "end": 2765
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2770,
    "end": 2771
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2771,
    "end": 2772
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2772,
    "end": 2773
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2773,
    "end": 2774
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2788,
    "end": 2789
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2861,
    "end": 2869
  },
  {
    "type": "Identifier",
    "value": "f21",
    "start": 2870,
    "end": 2873
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2873,
    "end": 2874
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2874,
    "end": 2875
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2875,
    "end": 2876
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 2877,
    "end": 2879
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2880,
    "end": 2881
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 2882,
    "end": 2891
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2891,
    "end": 2892
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2893,
    "end": 2894
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 2899,
    "end": 2902
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2903,
    "end": 2904
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2904,
    "end": 2905
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 2906,
    "end": 2907
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 2908,
    "end": 2909
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2910,
    "end": 2911
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2912,
    "end": 2913
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 2914,
    "end": 2915
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2915,
    "end": 2916
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2921,
    "end": 2922
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2922,
    "end": 2923
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2924,
    "end": 2926
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2927,
    "end": 2928
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2928,
    "end": 2929
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2930,
    "end": 2931
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2932,
    "end": 2933
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 2933,
    "end": 2934
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 2935,
    "end": 2937
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2937,
    "end": 2938
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2938,
    "end": 2939
  },
  {
    "type": "Punctuator",
    "value": "?.",
    "start": 2939,
    "end": 2941
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 2941,
    "end": 2942
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2942,
    "end": 2943
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2944,
    "end": 2945
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2946,
    "end": 2947
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 2947,
    "end": 2948
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 2949,
    "end": 2951
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 2952,
    "end": 2957
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2957,
    "end": 2958
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2963,
    "end": 2968
  },
  {
    "type": "Identifier",
    "value": "one",
    "start": 2969,
    "end": 2972
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2972,
    "end": 2973
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 2974,
    "end": 2975
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2976,
    "end": 2977
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2978,
    "end": 2979
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2979,
    "end": 2980
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2981,
    "end": 2982
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2984,
    "end": 2992
  },
  {
    "type": "Identifier",
    "value": "f22",
    "start": 2993,
    "end": 2996
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2996,
    "end": 2997
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2997,
    "end": 2998
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2998,
    "end": 2999
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 3000,
    "end": 3002
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3003,
    "end": 3004
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 3005,
    "end": 3014
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3014,
    "end": 3015
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3016,
    "end": 3017
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 3022,
    "end": 3025
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 3026,
    "end": 3027
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3027,
    "end": 3028
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 3029,
    "end": 3030
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3031,
    "end": 3032
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 3033,
    "end": 3034
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3035,
    "end": 3036
  },
  {
    "type": "Numeric",
    "value": "0",
    "start": 3037,
    "end": 3038
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3038,
    "end": 3039
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3044,
    "end": 3045
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 3045,
    "end": 3046
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 3047,
    "end": 3049
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3050,
    "end": 3051
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 3051,
    "end": 3052
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3053,
    "end": 3054
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 3055,
    "end": 3056
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3056,
    "end": 3057
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 3058,
    "end": 3060
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3060,
    "end": 3061
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3061,
    "end": 3062
  },
  {
    "type": "Punctuator",
    "value": "?.",
    "start": 3062,
    "end": 3064
  },
  {
    "type": "Identifier",
    "value": "charAt",
    "start": 3064,
    "end": 3070
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3070,
    "end": 3071
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 3071,
    "end": 3072
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3073,
    "end": 3074
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 3075,
    "end": 3076
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3076,
    "end": 3077
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 3078,
    "end": 3080
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 3081,
    "end": 3086
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3086,
    "end": 3087
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3092,
    "end": 3097
  },
  {
    "type": "Identifier",
    "value": "one",
    "start": 3098,
    "end": 3101
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3101,
    "end": 3102
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 3103,
    "end": 3104
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3105,
    "end": 3106
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 3107,
    "end": 3108
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3108,
    "end": 3109
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3110,
    "end": 3111
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 3113,
    "end": 3121
  },
  {
    "type": "Identifier",
    "value": "f23",
    "start": 3122,
    "end": 3125
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3125,
    "end": 3126
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3126,
    "end": 3127
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3127,
    "end": 3128
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3129,
    "end": 3130
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 3131,
    "end": 3134
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3134,
    "end": 3135
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 3136,
    "end": 3138
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3138,
    "end": 3139
  },
  {
    "type": "Identifier",
    "value": "empty",
    "start": 3140,
    "end": 3145
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3145,
    "end": 3146
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 3147,
    "end": 3148
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3149,
    "end": 3150
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3151,
    "end": 3152
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3153,
    "end": 3154
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 3155,
    "end": 3158
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3158,
    "end": 3159
  },
  {
    "type": "String",
    "value": "\"ok\"",
    "start": 3160,
    "end": 3164
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3165,
    "end": 3166
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3166,
    "end": 3167
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3168,
    "end": 3169
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 3174,
    "end": 3176
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3177,
    "end": 3178
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3178,
    "end": 3179
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3179,
    "end": 3180
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 3180,
    "end": 3181
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 3181,
    "end": 3184
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3184,
    "end": 3185
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 3186,
    "end": 3188
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3189,
    "end": 3190
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 3190,
    "end": 3195
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 3196,
    "end": 3198
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 3199,
    "end": 3203
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3203,
    "end": 3204
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3204,
    "end": 3205
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3206,
    "end": 3207
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3207,
    "end": 3208
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 3209,
    "end": 3213
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3214,
    "end": 3215
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3224,
    "end": 3225
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 3225,
    "end": 3226
  },
  {
    "type": "Identifier",
    "value": "empty",
    "start": 3226,
    "end": 3231
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3231,
    "end": 3232
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3237,
    "end": 3238
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3239,
    "end": 3240
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 3242,
    "end": 3250
  },
  {
    "type": "Identifier",
    "value": "f24",
    "start": 3251,
    "end": 3254
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3254,
    "end": 3255
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3255,
    "end": 3256
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3256,
    "end": 3257
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3258,
    "end": 3259
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 3260,
    "end": 3263
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3263,
    "end": 3264
  },
  {
    "type": "String",
    "value": "\"\"",
    "start": 3265,
    "end": 3267
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3267,
    "end": 3268
  },
  {
    "type": "Identifier",
    "value": "empty",
    "start": 3269,
    "end": 3274
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3274,
    "end": 3275
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 3276,
    "end": 3277
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3278,
    "end": 3279
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3280,
    "end": 3281
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3282,
    "end": 3283
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 3284,
    "end": 3287
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3287,
    "end": 3288
  },
  {
    "type": "String",
    "value": "\"ok\"",
    "start": 3289,
    "end": 3293
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3294,
    "end": 3295
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3295,
    "end": 3296
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3297,
    "end": 3298
  },
  {
    "type": "Keyword",
    "value": "if",
    "start": 3303,
    "end": 3305
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3306,
    "end": 3307
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3307,
    "end": 3308
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 3308,
    "end": 3309
  },
  {
    "type": "Identifier",
    "value": "tag",
    "start": 3309,
    "end": 3312
  },
  {
    "type": "Punctuator",
    "value": "!",
    "start": 3312,
    "end": 3313
  },
  {
    "type": "Punctuator",
    "value": "??",
    "start": 3314,
    "end": 3316
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3317,
    "end": 3318
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 3318,
    "end": 3323
  },
  {
    "type": "Punctuator",
    "value": "||",
    "start": 3324,
    "end": 3326
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 3327,
    "end": 3331
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3331,
    "end": 3332
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3332,
    "end": 3333
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3334,
    "end": 3335
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3335,
    "end": 3336
  },
  {
    "type": "Keyword",
    "value": "else",
    "start": 3337,
    "end": 3341
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3342,
    "end": 3343
  },
  {
    "type": "Identifier",
    "value": "u",
    "start": 3352,
    "end": 3353
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 3353,
    "end": 3354
  },
  {
    "type": "Identifier",
    "value": "empty",
    "start": 3354,
    "end": 3359
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3359,
    "end": 3360
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3365,
    "end": 3366
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3367,
    "end": 3368
  }
]
```
