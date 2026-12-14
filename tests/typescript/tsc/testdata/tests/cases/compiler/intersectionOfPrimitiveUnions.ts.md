__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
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
            "name": "mixed1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "b",
                          "raw": "\"b\"",
                          "start": 15,
                          "end": 18
                        },
                        "start": 15,
                        "end": 18
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "d",
                          "raw": "\"d\"",
                          "start": 21,
                          "end": 24
                        },
                        "start": 21,
                        "end": 24
                      },
                      {
                        "type": "TSNumberKeyword",
                        "start": 27,
                        "end": 33
                      }
                    ],
                    "start": 15,
                    "end": 33
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSStringKeyword",
                        "start": 38,
                        "end": 44
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 47,
                          "end": 48
                        },
                        "start": 47,
                        "end": 48
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 2,
                          "raw": "2",
                          "start": 51,
                          "end": 52
                        },
                        "start": 51,
                        "end": 52
                      }
                    ],
                    "start": 38,
                    "end": 52
                  }
                ],
                "start": 14,
                "end": 53
              },
              "start": 12,
              "end": 53
            },
            "start": 6,
            "end": 53
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 56,
            "end": 61
          },
          "definite": false,
          "start": 6,
          "end": 61
        }
      ],
      "declare": false,
      "start": 0,
      "end": 62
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
            "name": "mixed2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 78,
                          "end": 79
                        },
                        "start": 78,
                        "end": 79
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 3,
                          "raw": "3",
                          "start": 82,
                          "end": 83
                        },
                        "start": 82,
                        "end": 83
                      },
                      {
                        "type": "TSStringKeyword",
                        "start": 86,
                        "end": 92
                      }
                    ],
                    "start": 78,
                    "end": 92
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSNumberKeyword",
                        "start": 97,
                        "end": 103
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "a",
                          "raw": "\"a\"",
                          "start": 106,
                          "end": 109
                        },
                        "start": 106,
                        "end": 109
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "c",
                          "raw": "\"c\"",
                          "start": 112,
                          "end": 115
                        },
                        "start": 112,
                        "end": 115
                      }
                    ],
                    "start": 97,
                    "end": 115
                  }
                ],
                "start": 77,
                "end": 116
              },
              "start": 75,
              "end": 116
            },
            "start": 69,
            "end": 116
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 119,
            "end": 124
          },
          "definite": false,
          "start": 69,
          "end": 124
        }
      ],
      "declare": false,
      "start": 63,
      "end": 125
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
            "name": "mixed3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": null,
                          "raw": "2n",
                          "bigint": "2",
                          "start": 141,
                          "end": 143
                        },
                        "start": 141,
                        "end": 143
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 146,
                          "end": 147
                        },
                        "start": 146,
                        "end": 147
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "\"x\"",
                          "start": 150,
                          "end": 153
                        },
                        "start": 150,
                        "end": 153
                      },
                      {
                        "type": "TSBooleanKeyword",
                        "start": 156,
                        "end": 163
                      }
                    ],
                    "start": 141,
                    "end": 163
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSBigIntKeyword",
                        "start": 168,
                        "end": 174
                      },
                      {
                        "type": "TSNumberKeyword",
                        "start": 177,
                        "end": 183
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": true,
                          "raw": "true",
                          "start": 186,
                          "end": 190
                        },
                        "start": 186,
                        "end": 190
                      }
                    ],
                    "start": 168,
                    "end": 190
                  }
                ],
                "start": 140,
                "end": 191
              },
              "start": 138,
              "end": 191
            },
            "start": 132,
            "end": 191
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 194,
            "end": 199
          },
          "definite": false,
          "start": 132,
          "end": 199
        }
      ],
      "declare": false,
      "start": 126,
      "end": 200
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
            "name": "three",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "a",
                          "raw": "\"a\"",
                          "start": 215,
                          "end": 218
                        },
                        "start": 215,
                        "end": 218
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "b",
                          "raw": "\"b\"",
                          "start": 221,
                          "end": 224
                        },
                        "start": 221,
                        "end": 224
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "c",
                          "raw": "\"c\"",
                          "start": 227,
                          "end": 230
                        },
                        "start": 227,
                        "end": 230
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 233,
                          "end": 234
                        },
                        "start": 233,
                        "end": 234
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 2,
                          "raw": "2",
                          "start": 237,
                          "end": 238
                        },
                        "start": 237,
                        "end": 238
                      }
                    ],
                    "start": 215,
                    "end": 238
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSStringKeyword",
                        "start": 243,
                        "end": 249
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 252,
                          "end": 253
                        },
                        "start": 252,
                        "end": 253
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 2,
                          "raw": "2",
                          "start": 256,
                          "end": 257
                        },
                        "start": 256,
                        "end": 257
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 3,
                          "raw": "3",
                          "start": 260,
                          "end": 261
                        },
                        "start": 260,
                        "end": 261
                      }
                    ],
                    "start": 243,
                    "end": 261
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "c",
                          "raw": "\"c\"",
                          "start": 266,
                          "end": 269
                        },
                        "start": 266,
                        "end": 269
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "b",
                          "raw": "\"b\"",
                          "start": 272,
                          "end": 275
                        },
                        "start": 272,
                        "end": 275
                      },
                      {
                        "type": "TSNumberKeyword",
                        "start": 278,
                        "end": 284
                      }
                    ],
                    "start": 266,
                    "end": 284
                  }
                ],
                "start": 214,
                "end": 285
              },
              "start": 212,
              "end": 285
            },
            "start": 207,
            "end": 285
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 288,
            "end": 293
          },
          "definite": false,
          "start": 207,
          "end": 293
        }
      ],
      "declare": false,
      "start": 201,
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
            "name": "disjoint",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "a",
                          "raw": "\"a\"",
                          "start": 313,
                          "end": 316
                        },
                        "start": 313,
                        "end": 316
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "b",
                          "raw": "\"b\"",
                          "start": 319,
                          "end": 322
                        },
                        "start": 319,
                        "end": 322
                      }
                    ],
                    "start": 313,
                    "end": 322
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 327,
                          "end": 328
                        },
                        "start": 327,
                        "end": 328
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 2,
                          "raw": "2",
                          "start": 331,
                          "end": 332
                        },
                        "start": 331,
                        "end": 332
                      }
                    ],
                    "start": 327,
                    "end": 332
                  }
                ],
                "start": 312,
                "end": 333
              },
              "start": 310,
              "end": 333
            },
            "start": 302,
            "end": 333
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 336,
            "end": 341
          },
          "definite": false,
          "start": 302,
          "end": 341
        }
      ],
      "declare": false,
      "start": 296,
      "end": 342
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "E",
        "optional": false,
        "typeAnnotation": null,
        "start": 349,
        "end": 350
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
              "start": 353,
              "end": 354
            },
            "initializer": null,
            "computed": false,
            "start": 353,
            "end": 354
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "B",
              "optional": false,
              "typeAnnotation": null,
              "start": 356,
              "end": 357
            },
            "initializer": null,
            "computed": false,
            "start": 356,
            "end": 357
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "C",
              "optional": false,
              "typeAnnotation": null,
              "start": 359,
              "end": 360
            },
            "initializer": null,
            "computed": false,
            "start": 359,
            "end": 360
          }
        ],
        "start": 351,
        "end": 362
      },
      "const": false,
      "declare": false,
      "start": 344,
      "end": 362
    },
    {
      "type": "TSEnumDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "S",
        "optional": false,
        "typeAnnotation": null,
        "start": 368,
        "end": 369
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "X",
              "optional": false,
              "typeAnnotation": null,
              "start": 372,
              "end": 373
            },
            "initializer": {
              "type": "Literal",
              "value": "x",
              "raw": "\"x\"",
              "start": 376,
              "end": 379
            },
            "computed": false,
            "start": 372,
            "end": 379
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "Y",
              "optional": false,
              "typeAnnotation": null,
              "start": 381,
              "end": 382
            },
            "initializer": {
              "type": "Literal",
              "value": "y",
              "raw": "\"y\"",
              "start": 385,
              "end": 388
            },
            "computed": false,
            "start": 381,
            "end": 388
          }
        ],
        "start": 370,
        "end": 390
      },
      "const": false,
      "declare": false,
      "start": 363,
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
            "name": "enums1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "TSQualifiedName",
                          "left": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "E",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 406,
                            "end": 407
                          },
                          "right": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "C",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 408,
                            "end": 409
                          },
                          "start": 406,
                          "end": 409
                        },
                        "typeArguments": null,
                        "start": 406,
                        "end": 409
                      },
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "TSQualifiedName",
                          "left": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "E",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 412,
                            "end": 413
                          },
                          "right": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "A",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 414,
                            "end": 415
                          },
                          "start": 412,
                          "end": 415
                        },
                        "typeArguments": null,
                        "start": 412,
                        "end": 415
                      },
                      {
                        "type": "TSStringKeyword",
                        "start": 418,
                        "end": 424
                      }
                    ],
                    "start": 406,
                    "end": 424
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSNumberKeyword",
                        "start": 429,
                        "end": 435
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "q",
                          "raw": "\"q\"",
                          "start": 438,
                          "end": 441
                        },
                        "start": 438,
                        "end": 441
                      }
                    ],
                    "start": 429,
                    "end": 441
                  }
                ],
                "start": 405,
                "end": 442
              },
              "start": 403,
              "end": 442
            },
            "start": 397,
            "end": 442
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 445,
            "end": 450
          },
          "definite": false,
          "start": 397,
          "end": 450
        }
      ],
      "declare": false,
      "start": 391,
      "end": 451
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
            "name": "enums2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "TSQualifiedName",
                          "left": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "S",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 467,
                            "end": 468
                          },
                          "right": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "Y",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 469,
                            "end": 470
                          },
                          "start": 467,
                          "end": 470
                        },
                        "typeArguments": null,
                        "start": 467,
                        "end": 470
                      },
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "TSQualifiedName",
                          "left": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "S",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 473,
                            "end": 474
                          },
                          "right": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "X",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 475,
                            "end": 476
                          },
                          "start": 473,
                          "end": 476
                        },
                        "typeArguments": null,
                        "start": 473,
                        "end": 476
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 479,
                          "end": 480
                        },
                        "start": 479,
                        "end": 480
                      }
                    ],
                    "start": 467,
                    "end": 480
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSStringKeyword",
                        "start": 485,
                        "end": 491
                      },
                      {
                        "type": "TSNumberKeyword",
                        "start": 494,
                        "end": 500
                      }
                    ],
                    "start": 485,
                    "end": 500
                  }
                ],
                "start": 466,
                "end": 501
              },
              "start": 464,
              "end": 501
            },
            "start": 458,
            "end": 501
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 504,
            "end": 509
          },
          "definite": false,
          "start": 458,
          "end": 509
        }
      ],
      "declare": false,
      "start": 452,
      "end": 510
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
            "name": "enums3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "TSQualifiedName",
                          "left": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "E",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 526,
                            "end": 527
                          },
                          "right": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "B",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 528,
                            "end": 529
                          },
                          "start": 526,
                          "end": 529
                        },
                        "typeArguments": null,
                        "start": 526,
                        "end": 529
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "k",
                          "raw": "\"k\"",
                          "start": 532,
                          "end": 535
                        },
                        "start": 532,
                        "end": 535
                      }
                    ],
                    "start": 526,
                    "end": 535
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "E",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 540,
                          "end": 541
                        },
                        "typeArguments": null,
                        "start": 540,
                        "end": 541
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "k",
                          "raw": "\"k\"",
                          "start": 544,
                          "end": 547
                        },
                        "start": 544,
                        "end": 547
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "m",
                          "raw": "\"m\"",
                          "start": 550,
                          "end": 553
                        },
                        "start": 550,
                        "end": 553
                      }
                    ],
                    "start": 540,
                    "end": 553
                  }
                ],
                "start": 525,
                "end": 554
              },
              "start": 523,
              "end": 554
            },
            "start": 517,
            "end": 554
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 557,
            "end": 562
          },
          "definite": false,
          "start": 517,
          "end": 562
        }
      ],
      "declare": false,
      "start": 511,
      "end": 563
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
                "type": "TSTypeOperator",
                "operator": "unique",
                "typeAnnotation": {
                  "type": "TSSymbolKeyword",
                  "start": 590,
                  "end": 596
                },
                "start": 583,
                "end": 596
              },
              "start": 581,
              "end": 596
            },
            "start": 579,
            "end": 596
          },
          "init": null,
          "definite": false,
          "start": 579,
          "end": 596
        }
      ],
      "declare": true,
      "start": 565,
      "end": 597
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
                "type": "TSTypeOperator",
                "operator": "unique",
                "typeAnnotation": {
                  "type": "TSSymbolKeyword",
                  "start": 623,
                  "end": 629
                },
                "start": 616,
                "end": 629
              },
              "start": 614,
              "end": 629
            },
            "start": 612,
            "end": 629
          },
          "init": null,
          "definite": false,
          "start": 612,
          "end": 629
        }
      ],
      "declare": true,
      "start": 598,
      "end": 630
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
            "name": "symbols",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeQuery",
                        "exprName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "s2",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 654,
                          "end": 656
                        },
                        "typeArguments": null,
                        "start": 647,
                        "end": 656
                      },
                      {
                        "type": "TSTypeQuery",
                        "exprName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "s1",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 666,
                          "end": 668
                        },
                        "typeArguments": null,
                        "start": 659,
                        "end": 668
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "k",
                          "raw": "\"k\"",
                          "start": 671,
                          "end": 674
                        },
                        "start": 671,
                        "end": 674
                      }
                    ],
                    "start": 647,
                    "end": 674
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSSymbolKeyword",
                        "start": 679,
                        "end": 685
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "k",
                          "raw": "\"k\"",
                          "start": 688,
                          "end": 691
                        },
                        "start": 688,
                        "end": 691
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "q",
                          "raw": "\"q\"",
                          "start": 694,
                          "end": 697
                        },
                        "start": 694,
                        "end": 697
                      }
                    ],
                    "start": 679,
                    "end": 697
                  }
                ],
                "start": 646,
                "end": 698
              },
              "start": 644,
              "end": 698
            },
            "start": 637,
            "end": 698
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 701,
            "end": 706
          },
          "definite": false,
          "start": 637,
          "end": 706
        }
      ],
      "declare": false,
      "start": 631,
      "end": 707
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "P",
        "optional": false,
        "typeAnnotation": null,
        "start": 714,
        "end": 715
      },
      "typeParameters": null,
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
              "name": "a",
              "optional": false,
              "typeAnnotation": null,
              "start": 720,
              "end": 721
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
                      "value": "x",
                      "raw": "\"x\"",
                      "start": 724,
                      "end": 727
                    },
                    "start": 724,
                    "end": 727
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "y",
                      "raw": "\"y\"",
                      "start": 730,
                      "end": 733
                    },
                    "start": 730,
                    "end": 733
                  }
                ],
                "start": 724,
                "end": 733
              },
              "start": 722,
              "end": 733
            },
            "accessibility": null,
            "static": false,
            "start": 720,
            "end": 734
          },
          {
            "type": "TSPropertySignature",
            "computed": false,
            "optional": true,
            "readonly": false,
            "key": {
              "type": "Identifier",
              "decorators": [],
              "name": "b",
              "optional": false,
              "typeAnnotation": null,
              "start": 735,
              "end": 736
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
                      "value": "x",
                      "raw": "\"x\"",
                      "start": 739,
                      "end": 742
                    },
                    "start": 739,
                    "end": 742
                  },
                  {
                    "type": "TSLiteralType",
                    "literal": {
                      "type": "Literal",
                      "value": "z",
                      "raw": "\"z\"",
                      "start": 745,
                      "end": 748
                    },
                    "start": 745,
                    "end": 748
                  }
                ],
                "start": 739,
                "end": 748
              },
              "start": 737,
              "end": 748
            },
            "accessibility": null,
            "static": false,
            "start": 735,
            "end": 748
          }
        ],
        "start": 718,
        "end": 750
      },
      "declare": false,
      "start": 709,
      "end": 751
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
            "name": "p",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "P",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 769,
                  "end": 770
                },
                "typeArguments": null,
                "start": 769,
                "end": 770
              },
              "start": 767,
              "end": 770
            },
            "start": 766,
            "end": 770
          },
          "init": null,
          "definite": false,
          "start": 766,
          "end": 770
        }
      ],
      "declare": true,
      "start": 752,
      "end": 771
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "M",
        "optional": false,
        "typeAnnotation": null,
        "start": 777,
        "end": 778
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTypeQuery",
        "exprName": {
          "type": "TSQualifiedName",
          "left": {
            "type": "Identifier",
            "decorators": [],
            "name": "p",
            "optional": false,
            "typeAnnotation": null,
            "start": 788,
            "end": 789
          },
          "right": {
            "type": "Identifier",
            "decorators": [],
            "name": "a",
            "optional": false,
            "typeAnnotation": null,
            "start": 790,
            "end": 791
          },
          "start": 788,
          "end": 791
        },
        "typeArguments": null,
        "start": 781,
        "end": 791
      },
      "declare": false,
      "start": 772,
      "end": 792
    },
    {
      "type": "TSDeclareFunction",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "id",
        "optional": false,
        "typeAnnotation": null,
        "start": 810,
        "end": 812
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
              "start": 813,
              "end": 814
            },
            "constraint": null,
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 813,
            "end": 814
          }
        ],
        "start": 812,
        "end": 815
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
                "start": 819,
                "end": 820
              },
              "typeArguments": null,
              "start": 819,
              "end": 820
            },
            "start": 817,
            "end": 820
          },
          "start": 816,
          "end": 820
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
            "start": 823,
            "end": 824
          },
          "typeArguments": null,
          "start": 823,
          "end": 824
        },
        "start": 821,
        "end": 824
      },
      "body": null,
      "expression": false,
      "start": 793,
      "end": 825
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
            "name": "missing1",
            "optional": false,
            "typeAnnotation": null,
            "start": 832,
            "end": 840
          },
          "init": {
            "type": "CallExpression",
            "callee": {
              "type": "Identifier",
              "decorators": [],
              "name": "id",
              "optional": false,
              "typeAnnotation": null,
              "start": 843,
              "end": 845
            },
            "typeArguments": {
              "type": "TSTypeParameterInstantiation",
              "params": [
                {
                  "type": "TSIntersectionType",
                  "types": [
                    {
                      "type": "TSTypeReference",
                      "typeName": {
                        "type": "Identifier",
                        "decorators": [],
                        "name": "M",
                        "optional": false,
                        "typeAnnotation": null,
                        "start": 846,
                        "end": 847
                      },
                      "typeArguments": null,
                      "start": 846,
                      "end": 847
                    },
                    {
                      "type": "TSUnionType",
                      "types": [
                        {
                          "type": "TSLiteralType",
                          "literal": {
                            "type": "Literal",
                            "value": "x",
                            "raw": "\"x\"",
                            "start": 851,
                            "end": 854
                          },
                          "start": 851,
                          "end": 854
                        },
                        {
                          "type": "TSUndefinedKeyword",
                          "start": 857,
                          "end": 866
                        }
                      ],
                      "start": 851,
                      "end": 866
                    }
                  ],
                  "start": 846,
                  "end": 867
                }
              ],
              "start": 845,
              "end": 868
            },
            "arguments": [
              {
                "type": "Identifier",
                "decorators": [],
                "name": "undefined",
                "optional": false,
                "typeAnnotation": null,
                "start": 869,
                "end": 878
              }
            ],
            "optional": false,
            "start": 843,
            "end": 879
          },
          "definite": false,
          "start": 832,
          "end": 879
        }
      ],
      "declare": false,
      "start": 826,
      "end": 880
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
            "name": "missing2",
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
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 899,
                      "end": 900
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "\"x\"",
                          "start": 903,
                          "end": 906
                        },
                        "start": 903,
                        "end": 906
                      },
                      "start": 901,
                      "end": 906
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 899,
                    "end": 906
                  }
                ],
                "start": 897,
                "end": 908
              },
              "start": 895,
              "end": 908
            },
            "start": 887,
            "end": 908
          },
          "init": {
            "type": "ObjectExpression",
            "properties": [
              {
                "type": "Property",
                "kind": "init",
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 913,
                  "end": 914
                },
                "value": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "missing1",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 916,
                  "end": 924
                },
                "method": false,
                "shorthand": false,
                "computed": false,
                "optional": false,
                "start": 913,
                "end": 924
              }
            ],
            "start": 911,
            "end": 926
          },
          "definite": false,
          "start": 887,
          "end": 926
        }
      ],
      "declare": false,
      "start": 881,
      "end": 927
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
            "name": "missing3",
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
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 946,
                      "end": 947
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "\"x\"",
                          "start": 950,
                          "end": 953
                        },
                        "start": 950,
                        "end": 953
                      },
                      "start": 948,
                      "end": 953
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 946,
                    "end": 953
                  }
                ],
                "start": 944,
                "end": 955
              },
              "start": 942,
              "end": 955
            },
            "start": 934,
            "end": 955
          },
          "init": {
            "type": "ObjectExpression",
            "properties": [
              {
                "type": "Property",
                "kind": "init",
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 960,
                  "end": 961
                },
                "value": {
                  "type": "TSAsExpression",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "undefined",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 963,
                    "end": 972
                  },
                  "typeAnnotation": {
                    "type": "TSIntersectionType",
                    "types": [
                      {
                        "type": "TSUnionType",
                        "types": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": "x",
                              "raw": "\"x\"",
                              "start": 977,
                              "end": 980
                            },
                            "start": 977,
                            "end": 980
                          },
                          {
                            "type": "TSUndefinedKeyword",
                            "start": 983,
                            "end": 992
                          }
                        ],
                        "start": 977,
                        "end": 992
                      },
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "M",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 996,
                          "end": 997
                        },
                        "typeArguments": null,
                        "start": 996,
                        "end": 997
                      }
                    ],
                    "start": 976,
                    "end": 997
                  },
                  "start": 963,
                  "end": 997
                },
                "method": false,
                "shorthand": false,
                "computed": false,
                "optional": false,
                "start": 960,
                "end": 997
              }
            ],
            "start": 958,
            "end": 999
          },
          "definite": false,
          "start": 934,
          "end": 999
        }
      ],
      "declare": false,
      "start": 928,
      "end": 1000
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
            "name": "missing4",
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
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1019,
                      "end": 1020
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "\"x\"",
                          "start": 1023,
                          "end": 1026
                        },
                        "start": 1023,
                        "end": 1026
                      },
                      "start": 1021,
                      "end": 1026
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1019,
                    "end": 1026
                  }
                ],
                "start": 1017,
                "end": 1028
              },
              "start": 1015,
              "end": 1028
            },
            "start": 1007,
            "end": 1028
          },
          "init": {
            "type": "ObjectExpression",
            "properties": [
              {
                "type": "Property",
                "kind": "init",
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1033,
                  "end": 1034
                },
                "value": {
                  "type": "TSAsExpression",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "undefined",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1036,
                    "end": 1045
                  },
                  "typeAnnotation": {
                    "type": "TSIntersectionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "M",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1049,
                          "end": 1050
                        },
                        "typeArguments": null,
                        "start": 1049,
                        "end": 1050
                      },
                      {
                        "type": "TSTypeQuery",
                        "exprName": {
                          "type": "TSQualifiedName",
                          "left": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "p",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1060,
                            "end": 1061
                          },
                          "right": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "b",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 1062,
                            "end": 1063
                          },
                          "start": 1060,
                          "end": 1063
                        },
                        "typeArguments": null,
                        "start": 1053,
                        "end": 1063
                      }
                    ],
                    "start": 1049,
                    "end": 1063
                  },
                  "start": 1036,
                  "end": 1063
                },
                "method": false,
                "shorthand": false,
                "computed": false,
                "optional": false,
                "start": 1033,
                "end": 1063
              }
            ],
            "start": 1031,
            "end": 1065
          },
          "definite": false,
          "start": 1007,
          "end": 1065
        }
      ],
      "declare": false,
      "start": 1001,
      "end": 1066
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
            "name": "missing5",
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
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1085,
                      "end": 1086
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "\"x\"",
                          "start": 1089,
                          "end": 1092
                        },
                        "start": 1089,
                        "end": 1092
                      },
                      "start": 1087,
                      "end": 1092
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1085,
                    "end": 1092
                  }
                ],
                "start": 1083,
                "end": 1094
              },
              "start": 1081,
              "end": 1094
            },
            "start": 1073,
            "end": 1094
          },
          "init": {
            "type": "ObjectExpression",
            "properties": [
              {
                "type": "Property",
                "kind": "init",
                "key": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1099,
                  "end": 1100
                },
                "value": {
                  "type": "TSAsExpression",
                  "expression": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "undefined",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 1102,
                    "end": 1111
                  },
                  "typeAnnotation": {
                    "type": "TSIntersectionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "M",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1115,
                          "end": 1116
                        },
                        "typeArguments": null,
                        "start": 1115,
                        "end": 1116
                      },
                      {
                        "type": "TSUnionType",
                        "types": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": "x",
                              "raw": "\"x\"",
                              "start": 1120,
                              "end": 1123
                            },
                            "start": 1120,
                            "end": 1123
                          },
                          {
                            "type": "TSUndefinedKeyword",
                            "start": 1126,
                            "end": 1135
                          }
                        ],
                        "start": 1120,
                        "end": 1135
                      },
                      {
                        "type": "TSUnionType",
                        "types": [
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": "x",
                              "raw": "\"x\"",
                              "start": 1140,
                              "end": 1143
                            },
                            "start": 1140,
                            "end": 1143
                          },
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": "y",
                              "raw": "\"y\"",
                              "start": 1146,
                              "end": 1149
                            },
                            "start": 1146,
                            "end": 1149
                          },
                          {
                            "type": "TSUndefinedKeyword",
                            "start": 1152,
                            "end": 1161
                          }
                        ],
                        "start": 1140,
                        "end": 1161
                      }
                    ],
                    "start": 1115,
                    "end": 1162
                  },
                  "start": 1102,
                  "end": 1162
                },
                "method": false,
                "shorthand": false,
                "computed": false,
                "optional": false,
                "start": 1099,
                "end": 1162
              }
            ],
            "start": 1097,
            "end": 1164
          },
          "definite": false,
          "start": 1073,
          "end": 1164
        }
      ],
      "declare": false,
      "start": 1067,
      "end": 1165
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
            "name": "missing6",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSUndefinedKeyword",
                        "start": 1183,
                        "end": 1192
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 1195,
                          "end": 1196
                        },
                        "start": 1195,
                        "end": 1196
                      }
                    ],
                    "start": 1183,
                    "end": 1196
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSNumberKeyword",
                        "start": 1201,
                        "end": 1207
                      },
                      {
                        "type": "TSNullKeyword",
                        "start": 1210,
                        "end": 1214
                      }
                    ],
                    "start": 1201,
                    "end": 1214
                  }
                ],
                "start": 1182,
                "end": 1215
              },
              "start": 1180,
              "end": 1215
            },
            "start": 1172,
            "end": 1215
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 1218,
            "end": 1223
          },
          "definite": false,
          "start": 1172,
          "end": 1223
        }
      ],
      "declare": false,
      "start": 1166,
      "end": 1224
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
            "name": "left",
            "optional": false,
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
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1247,
                      "end": 1248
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
                              "value": "x",
                              "raw": "\"x\"",
                              "start": 1250,
                              "end": 1253
                            },
                            "start": 1250,
                            "end": 1253
                          },
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": "y",
                              "raw": "\"y\"",
                              "start": 1256,
                              "end": 1259
                            },
                            "start": 1256,
                            "end": 1259
                          }
                        ],
                        "start": 1250,
                        "end": 1259
                      },
                      "start": 1248,
                      "end": 1259
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1247,
                    "end": 1260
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
                      "start": 1261,
                      "end": 1262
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
                              "value": "x",
                              "raw": "\"x\"",
                              "start": 1264,
                              "end": 1267
                            },
                            "start": 1264,
                            "end": 1267
                          },
                          {
                            "type": "TSLiteralType",
                            "literal": {
                              "type": "Literal",
                              "value": "y",
                              "raw": "\"y\"",
                              "start": 1270,
                              "end": 1273
                            },
                            "start": 1270,
                            "end": 1273
                          }
                        ],
                        "start": 1264,
                        "end": 1273
                      },
                      "start": 1262,
                      "end": 1273
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1261,
                    "end": 1273
                  }
                ],
                "start": 1245,
                "end": 1275
              },
              "start": 1243,
              "end": 1275
            },
            "start": 1239,
            "end": 1275
          },
          "init": null,
          "definite": false,
          "start": 1239,
          "end": 1275
        }
      ],
      "declare": true,
      "start": 1225,
      "end": 1276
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
            "name": "right",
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
                      "name": "a",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1300,
                      "end": 1301
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSIntersectionType",
                        "types": [
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "M",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1304,
                              "end": 1305
                            },
                            "typeArguments": null,
                            "start": 1304,
                            "end": 1305
                          },
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSLiteralType",
                                "literal": {
                                  "type": "Literal",
                                  "value": "x",
                                  "raw": "\"x\"",
                                  "start": 1309,
                                  "end": 1312
                                },
                                "start": 1309,
                                "end": 1312
                              },
                              {
                                "type": "TSUndefinedKeyword",
                                "start": 1315,
                                "end": 1324
                              }
                            ],
                            "start": 1309,
                            "end": 1324
                          }
                        ],
                        "start": 1304,
                        "end": 1325
                      },
                      "start": 1302,
                      "end": 1325
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1300,
                    "end": 1326
                  },
                  {
                    "type": "TSPropertySignature",
                    "computed": false,
                    "optional": true,
                    "readonly": false,
                    "key": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "b",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1327,
                      "end": 1328
                    },
                    "typeAnnotation": {
                      "type": "TSTypeAnnotation",
                      "typeAnnotation": {
                        "type": "TSIntersectionType",
                        "types": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSLiteralType",
                                "literal": {
                                  "type": "Literal",
                                  "value": "x",
                                  "raw": "\"x\"",
                                  "start": 1332,
                                  "end": 1335
                                },
                                "start": 1332,
                                "end": 1335
                              },
                              {
                                "type": "TSUndefinedKeyword",
                                "start": 1338,
                                "end": 1347
                              }
                            ],
                            "start": 1332,
                            "end": 1347
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "M",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1351,
                              "end": 1352
                            },
                            "typeArguments": null,
                            "start": 1351,
                            "end": 1352
                          }
                        ],
                        "start": 1331,
                        "end": 1352
                      },
                      "start": 1329,
                      "end": 1352
                    },
                    "accessibility": null,
                    "static": false,
                    "start": 1327,
                    "end": 1352
                  }
                ],
                "start": 1298,
                "end": 1354
              },
              "start": 1296,
              "end": 1354
            },
            "start": 1291,
            "end": 1354
          },
          "init": null,
          "definite": false,
          "start": 1291,
          "end": 1354
        }
      ],
      "declare": true,
      "start": 1277,
      "end": 1355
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
            "name": "spread",
            "optional": false,
            "typeAnnotation": null,
            "start": 1362,
            "end": 1368
          },
          "init": {
            "type": "ObjectExpression",
            "properties": [
              {
                "type": "SpreadElement",
                "argument": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "left",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1376,
                  "end": 1380
                },
                "start": 1373,
                "end": 1380
              },
              {
                "type": "SpreadElement",
                "argument": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "right",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1385,
                  "end": 1390
                },
                "start": 1382,
                "end": 1390
              }
            ],
            "start": 1371,
            "end": 1392
          },
          "definite": false,
          "start": 1362,
          "end": 1392
        }
      ],
      "declare": false,
      "start": 1356,
      "end": 1393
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
            "name": "spreadA",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNumberKeyword",
                "start": 1409,
                "end": 1415
              },
              "start": 1407,
              "end": 1415
            },
            "start": 1400,
            "end": 1415
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "spread",
              "optional": false,
              "typeAnnotation": null,
              "start": 1418,
              "end": 1424
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "a",
              "optional": false,
              "typeAnnotation": null,
              "start": 1425,
              "end": 1426
            },
            "optional": false,
            "computed": false,
            "start": 1418,
            "end": 1426
          },
          "definite": false,
          "start": 1400,
          "end": 1426
        }
      ],
      "declare": false,
      "start": 1394,
      "end": 1427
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
            "name": "spreadB",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSNumberKeyword",
                "start": 1443,
                "end": 1449
              },
              "start": 1441,
              "end": 1449
            },
            "start": 1434,
            "end": 1449
          },
          "init": {
            "type": "MemberExpression",
            "object": {
              "type": "Identifier",
              "decorators": [],
              "name": "spread",
              "optional": false,
              "typeAnnotation": null,
              "start": 1452,
              "end": 1458
            },
            "property": {
              "type": "Identifier",
              "decorators": [],
              "name": "b",
              "optional": false,
              "typeAnnotation": null,
              "start": 1459,
              "end": 1460
            },
            "optional": false,
            "computed": false,
            "start": 1452,
            "end": 1460
          },
          "definite": false,
          "start": 1434,
          "end": 1460
        }
      ],
      "declare": false,
      "start": 1428,
      "end": 1461
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "D",
        "optional": false,
        "typeAnnotation": null,
        "start": 1468,
        "end": 1469
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSUnionType",
        "types": [
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "0",
              "raw": "\"0\"",
              "start": 1472,
              "end": 1475
            },
            "start": 1472,
            "end": 1475
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "1",
              "raw": "\"1\"",
              "start": 1478,
              "end": 1481
            },
            "start": 1478,
            "end": 1481
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "2",
              "raw": "\"2\"",
              "start": 1484,
              "end": 1487
            },
            "start": 1484,
            "end": 1487
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "3",
              "raw": "\"3\"",
              "start": 1490,
              "end": 1493
            },
            "start": 1490,
            "end": 1493
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "4",
              "raw": "\"4\"",
              "start": 1496,
              "end": 1499
            },
            "start": 1496,
            "end": 1499
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "5",
              "raw": "\"5\"",
              "start": 1502,
              "end": 1505
            },
            "start": 1502,
            "end": 1505
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "6",
              "raw": "\"6\"",
              "start": 1508,
              "end": 1511
            },
            "start": 1508,
            "end": 1511
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "7",
              "raw": "\"7\"",
              "start": 1514,
              "end": 1517
            },
            "start": 1514,
            "end": 1517
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "8",
              "raw": "\"8\"",
              "start": 1520,
              "end": 1523
            },
            "start": 1520,
            "end": 1523
          },
          {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": "9",
              "raw": "\"9\"",
              "start": 1526,
              "end": 1529
            },
            "start": 1526,
            "end": 1529
          }
        ],
        "start": 1472,
        "end": 1529
      },
      "declare": false,
      "start": 1463,
      "end": 1530
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "K3",
        "optional": false,
        "typeAnnotation": null,
        "start": 1536,
        "end": 1538
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1541,
            "end": 1544
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1545,
            "end": 1548
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1549,
            "end": 1552
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": true,
            "start": 1553,
            "end": 1555
          }
        ],
        "types": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 1544,
              "end": 1545
            },
            "typeArguments": null,
            "start": 1544,
            "end": 1545
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 1548,
              "end": 1549
            },
            "typeArguments": null,
            "start": 1548,
            "end": 1549
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 1552,
              "end": 1553
            },
            "typeArguments": null,
            "start": 1552,
            "end": 1553
          }
        ],
        "start": 1541,
        "end": 1555
      },
      "declare": false,
      "start": 1531,
      "end": 1556
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "K3Five",
        "optional": false,
        "typeAnnotation": null,
        "start": 1562,
        "end": 1568
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1571,
            "end": 1574
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1575,
            "end": 1578
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "5",
              "cooked": "5"
            },
            "tail": true,
            "start": 1579,
            "end": 1582
          }
        ],
        "types": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 1574,
              "end": 1575
            },
            "typeArguments": null,
            "start": 1574,
            "end": 1575
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 1578,
              "end": 1579
            },
            "typeArguments": null,
            "start": 1578,
            "end": 1579
          }
        ],
        "start": 1571,
        "end": 1582
      },
      "declare": false,
      "start": 1557,
      "end": 1583
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "K3Odd",
        "optional": false,
        "typeAnnotation": null,
        "start": 1589,
        "end": 1594
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1597,
            "end": 1600
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1601,
            "end": 1604
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1605,
            "end": 1608
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": true,
            "start": 1635,
            "end": 1637
          }
        ],
        "types": [
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 1600,
              "end": 1601
            },
            "typeArguments": null,
            "start": 1600,
            "end": 1601
          },
          {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "D",
              "optional": false,
              "typeAnnotation": null,
              "start": 1604,
              "end": 1605
            },
            "typeArguments": null,
            "start": 1604,
            "end": 1605
          },
          {
            "type": "TSUnionType",
            "types": [
              {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "1",
                  "raw": "\"1\"",
                  "start": 1608,
                  "end": 1611
                },
                "start": 1608,
                "end": 1611
              },
              {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "3",
                  "raw": "\"3\"",
                  "start": 1614,
                  "end": 1617
                },
                "start": 1614,
                "end": 1617
              },
              {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "5",
                  "raw": "\"5\"",
                  "start": 1620,
                  "end": 1623
                },
                "start": 1620,
                "end": 1623
              },
              {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "7",
                  "raw": "\"7\"",
                  "start": 1626,
                  "end": 1629
                },
                "start": 1626,
                "end": 1629
              },
              {
                "type": "TSLiteralType",
                "literal": {
                  "type": "Literal",
                  "value": "9",
                  "raw": "\"9\"",
                  "start": 1632,
                  "end": 1635
                },
                "start": 1632,
                "end": 1635
              }
            ],
            "start": 1608,
            "end": 1635
          }
        ],
        "start": 1597,
        "end": 1637
      },
      "declare": false,
      "start": 1584,
      "end": 1638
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
            "name": "large1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "K3",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 1653,
                      "end": 1655
                    },
                    "typeArguments": null,
                    "start": 1653,
                    "end": 1655
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "K3Five",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1659,
                          "end": 1665
                        },
                        "typeArguments": null,
                        "start": 1659,
                        "end": 1665
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 7,
                          "raw": "7",
                          "start": 1668,
                          "end": 1669
                        },
                        "start": 1668,
                        "end": 1669
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": "x",
                          "raw": "\"x\"",
                          "start": 1672,
                          "end": 1675
                        },
                        "start": 1672,
                        "end": 1675
                      }
                    ],
                    "start": 1659,
                    "end": 1675
                  }
                ],
                "start": 1653,
                "end": 1676
              },
              "start": 1651,
              "end": 1676
            },
            "start": 1645,
            "end": 1676
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 1679,
            "end": 1684
          },
          "definite": false,
          "start": 1645,
          "end": 1684
        }
      ],
      "declare": false,
      "start": 1639,
      "end": 1685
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
            "name": "large2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "K3",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1701,
                          "end": 1703
                        },
                        "typeArguments": null,
                        "start": 1701,
                        "end": 1703
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 1706,
                          "end": 1707
                        },
                        "start": 1706,
                        "end": 1707
                      }
                    ],
                    "start": 1701,
                    "end": 1707
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "K3Odd",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1712,
                          "end": 1717
                        },
                        "typeArguments": null,
                        "start": 1712,
                        "end": 1717
                      },
                      {
                        "type": "TSNumberKeyword",
                        "start": 1720,
                        "end": 1726
                      }
                    ],
                    "start": 1712,
                    "end": 1726
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTemplateLiteralType",
                        "quasis": [
                          {
                            "type": "TemplateElement",
                            "value": {
                              "raw": "",
                              "cooked": ""
                            },
                            "tail": false,
                            "start": 1731,
                            "end": 1734
                          },
                          {
                            "type": "TemplateElement",
                            "value": {
                              "raw": "",
                              "cooked": ""
                            },
                            "tail": false,
                            "start": 1743,
                            "end": 1746
                          },
                          {
                            "type": "TemplateElement",
                            "value": {
                              "raw": "",
                              "cooked": ""
                            },
                            "tail": false,
                            "start": 1747,
                            "end": 1750
                          },
                          {
                            "type": "TemplateElement",
                            "value": {
                              "raw": "",
                              "cooked": ""
                            },
                            "tail": true,
                            "start": 1751,
                            "end": 1753
                          }
                        ],
                        "types": [
                          {
                            "type": "TSUnionType",
                            "types": [
                              {
                                "type": "TSLiteralType",
                                "literal": {
                                  "type": "Literal",
                                  "value": "1",
                                  "raw": "\"1\"",
                                  "start": 1734,
                                  "end": 1737
                                },
                                "start": 1734,
                                "end": 1737
                              },
                              {
                                "type": "TSLiteralType",
                                "literal": {
                                  "type": "Literal",
                                  "value": "2",
                                  "raw": "\"2\"",
                                  "start": 1740,
                                  "end": 1743
                                },
                                "start": 1740,
                                "end": 1743
                              }
                            ],
                            "start": 1734,
                            "end": 1743
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "D",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1746,
                              "end": 1747
                            },
                            "typeArguments": null,
                            "start": 1746,
                            "end": 1747
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "D",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1750,
                              "end": 1751
                            },
                            "typeArguments": null,
                            "start": 1750,
                            "end": 1751
                          }
                        ],
                        "start": 1731,
                        "end": 1753
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 2,
                          "raw": "2",
                          "start": 1756,
                          "end": 1757
                        },
                        "start": 1756,
                        "end": 1757
                      }
                    ],
                    "start": 1731,
                    "end": 1757
                  }
                ],
                "start": 1700,
                "end": 1758
              },
              "start": 1698,
              "end": 1758
            },
            "start": 1692,
            "end": 1758
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 1761,
            "end": 1766
          },
          "definite": false,
          "start": 1692,
          "end": 1766
        }
      ],
      "declare": false,
      "start": 1686,
      "end": 1767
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
            "name": "large3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSIntersectionType",
                "types": [
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTypeReference",
                        "typeName": {
                          "type": "Identifier",
                          "decorators": [],
                          "name": "K3",
                          "optional": false,
                          "typeAnnotation": null,
                          "start": 1783,
                          "end": 1785
                        },
                        "typeArguments": null,
                        "start": 1783,
                        "end": 1785
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 1,
                          "raw": "1",
                          "start": 1788,
                          "end": 1789
                        },
                        "start": 1788,
                        "end": 1789
                      }
                    ],
                    "start": 1783,
                    "end": 1789
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSStringKeyword",
                        "start": 1794,
                        "end": 1800
                      },
                      {
                        "type": "TSLiteralType",
                        "literal": {
                          "type": "Literal",
                          "value": 2,
                          "raw": "2",
                          "start": 1803,
                          "end": 1804
                        },
                        "start": 1803,
                        "end": 1804
                      }
                    ],
                    "start": 1794,
                    "end": 1804
                  },
                  {
                    "type": "TSUnionType",
                    "types": [
                      {
                        "type": "TSTemplateLiteralType",
                        "quasis": [
                          {
                            "type": "TemplateElement",
                            "value": {
                              "raw": "9",
                              "cooked": "9"
                            },
                            "tail": false,
                            "start": 1809,
                            "end": 1813
                          },
                          {
                            "type": "TemplateElement",
                            "value": {
                              "raw": "",
                              "cooked": ""
                            },
                            "tail": false,
                            "start": 1814,
                            "end": 1817
                          },
                          {
                            "type": "TemplateElement",
                            "value": {
                              "raw": "",
                              "cooked": ""
                            },
                            "tail": true,
                            "start": 1818,
                            "end": 1820
                          }
                        ],
                        "types": [
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "D",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1813,
                              "end": 1814
                            },
                            "typeArguments": null,
                            "start": 1813,
                            "end": 1814
                          },
                          {
                            "type": "TSTypeReference",
                            "typeName": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "D",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 1817,
                              "end": 1818
                            },
                            "typeArguments": null,
                            "start": 1817,
                            "end": 1818
                          }
                        ],
                        "start": 1809,
                        "end": 1820
                      },
                      {
                        "type": "TSNumberKeyword",
                        "start": 1823,
                        "end": 1829
                      }
                    ],
                    "start": 1809,
                    "end": 1829
                  }
                ],
                "start": 1782,
                "end": 1830
              },
              "start": 1780,
              "end": 1830
            },
            "start": 1774,
            "end": 1830
          },
          "init": {
            "type": "Literal",
            "value": "zzz",
            "raw": "\"zzz\"",
            "start": 1833,
            "end": 1838
          },
          "definite": false,
          "start": 1774,
          "end": 1838
        }
      ],
      "declare": false,
      "start": 1768,
      "end": 1839
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "BigOk",
        "optional": false,
        "typeAnnotation": null,
        "start": 1845,
        "end": 1850
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSConditionalType",
        "checkType": {
          "type": "TSIntersectionType",
          "types": [
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "K3",
                "optional": false,
                "typeAnnotation": null,
                "start": 1853,
                "end": 1855
              },
              "typeArguments": null,
              "start": 1853,
              "end": 1855
            },
            {
              "type": "TSTypeReference",
              "typeName": {
                "type": "Identifier",
                "decorators": [],
                "name": "K3Odd",
                "optional": false,
                "typeAnnotation": null,
                "start": 1858,
                "end": 1863
              },
              "typeArguments": null,
              "start": 1858,
              "end": 1863
            }
          ],
          "start": 1853,
          "end": 1863
        },
        "extendsType": {
          "type": "TSTypeReference",
          "typeName": {
            "type": "Identifier",
            "decorators": [],
            "name": "K3Odd",
            "optional": false,
            "typeAnnotation": null,
            "start": 1872,
            "end": 1877
          },
          "typeArguments": null,
          "start": 1872,
          "end": 1877
        },
        "trueType": {
          "type": "TSConditionalType",
          "checkType": {
            "type": "TSTypeReference",
            "typeName": {
              "type": "Identifier",
              "decorators": [],
              "name": "K3Odd",
              "optional": false,
              "typeAnnotation": null,
              "start": 1881,
              "end": 1886
            },
            "typeArguments": null,
            "start": 1881,
            "end": 1886
          },
          "extendsType": {
            "type": "TSIntersectionType",
            "types": [
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K3",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1895,
                  "end": 1897
                },
                "typeArguments": null,
                "start": 1895,
                "end": 1897
              },
              {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "K3Odd",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1900,
                  "end": 1905
                },
                "typeArguments": null,
                "start": 1900,
                "end": 1905
              }
            ],
            "start": 1895,
            "end": 1905
          },
          "trueType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": true,
              "raw": "true",
              "start": 1908,
              "end": 1912
            },
            "start": 1908,
            "end": 1912
          },
          "falseType": {
            "type": "TSLiteralType",
            "literal": {
              "type": "Literal",
              "value": false,
              "raw": "false",
              "start": 1915,
              "end": 1920
            },
            "start": 1915,
            "end": 1920
          },
          "start": 1881,
          "end": 1920
        },
        "falseType": {
          "type": "TSLiteralType",
          "literal": {
            "type": "Literal",
            "value": false,
            "raw": "false",
            "start": 1924,
            "end": 1929
          },
          "start": 1924,
          "end": 1929
        },
        "start": 1853,
        "end": 1929
      },
      "declare": false,
      "start": 1840,
      "end": 1930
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
            "name": "bigOk",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "BigOk",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1944,
                  "end": 1949
                },
                "typeArguments": null,
                "start": 1944,
                "end": 1949
              },
              "start": 1942,
              "end": 1949
            },
            "start": 1937,
            "end": 1949
          },
          "init": {
            "type": "Literal",
            "value": false,
            "raw": "false",
            "start": 1952,
            "end": 1957
          },
          "definite": false,
          "start": 1937,
          "end": 1957
        }
      ],
      "declare": false,
      "start": 1931,
      "end": 1958
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 1958
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "const",
    "start": 0,
    "end": 5
  },
  {
    "type": "Identifier",
    "value": "mixed1",
    "start": 6,
    "end": 12
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 12,
    "end": 13
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 14,
    "end": 15
  },
  {
    "type": "String",
    "value": "\"b\"",
    "start": 15,
    "end": 18
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 19,
    "end": 20
  },
  {
    "type": "String",
    "value": "\"d\"",
    "start": 21,
    "end": 24
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 25,
    "end": 26
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 27,
    "end": 33
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 33,
    "end": 34
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 35,
    "end": 36
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 37,
    "end": 38
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 38,
    "end": 44
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 45,
    "end": 46
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 47,
    "end": 48
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 49,
    "end": 50
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 51,
    "end": 52
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 52,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 54,
    "end": 55
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 56,
    "end": 61
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 61,
    "end": 62
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 63,
    "end": 68
  },
  {
    "type": "Identifier",
    "value": "mixed2",
    "start": 69,
    "end": 75
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 75,
    "end": 76
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 77,
    "end": 78
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 78,
    "end": 79
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 80,
    "end": 81
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 82,
    "end": 83
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 84,
    "end": 85
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 86,
    "end": 92
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 92,
    "end": 93
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 94,
    "end": 95
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 96,
    "end": 97
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 97,
    "end": 103
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 104,
    "end": 105
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 106,
    "end": 109
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 110,
    "end": 111
  },
  {
    "type": "String",
    "value": "\"c\"",
    "start": 112,
    "end": 115
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 115,
    "end": 116
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 117,
    "end": 118
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 119,
    "end": 124
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 124,
    "end": 125
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 126,
    "end": 131
  },
  {
    "type": "Identifier",
    "value": "mixed3",
    "start": 132,
    "end": 138
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 138,
    "end": 139
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 140,
    "end": 141
  },
  {
    "type": "Numeric",
    "value": "2n",
    "start": 141,
    "end": 143
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 144,
    "end": 145
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 146,
    "end": 147
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 148,
    "end": 149
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 150,
    "end": 153
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 154,
    "end": 155
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 156,
    "end": 163
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 163,
    "end": 164
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 165,
    "end": 166
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 167,
    "end": 168
  },
  {
    "type": "Identifier",
    "value": "bigint",
    "start": 168,
    "end": 174
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 175,
    "end": 176
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 177,
    "end": 183
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 184,
    "end": 185
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 186,
    "end": 190
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 190,
    "end": 191
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 192,
    "end": 193
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 194,
    "end": 199
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 199,
    "end": 200
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 201,
    "end": 206
  },
  {
    "type": "Identifier",
    "value": "three",
    "start": 207,
    "end": 212
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 212,
    "end": 213
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 214,
    "end": 215
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 215,
    "end": 218
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 219,
    "end": 220
  },
  {
    "type": "String",
    "value": "\"b\"",
    "start": 221,
    "end": 224
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 225,
    "end": 226
  },
  {
    "type": "String",
    "value": "\"c\"",
    "start": 227,
    "end": 230
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 231,
    "end": 232
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 233,
    "end": 234
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 235,
    "end": 236
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 237,
    "end": 238
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 238,
    "end": 239
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 240,
    "end": 241
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 242,
    "end": 243
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 243,
    "end": 249
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 250,
    "end": 251
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 252,
    "end": 253
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 254,
    "end": 255
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 256,
    "end": 257
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 258,
    "end": 259
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 260,
    "end": 261
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 261,
    "end": 262
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 263,
    "end": 264
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 265,
    "end": 266
  },
  {
    "type": "String",
    "value": "\"c\"",
    "start": 266,
    "end": 269
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 270,
    "end": 271
  },
  {
    "type": "String",
    "value": "\"b\"",
    "start": 272,
    "end": 275
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 276,
    "end": 277
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 278,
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
    "value": "=",
    "start": 286,
    "end": 287
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 288,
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
    "value": "disjoint",
    "start": 302,
    "end": 310
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 310,
    "end": 311
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 312,
    "end": 313
  },
  {
    "type": "String",
    "value": "\"a\"",
    "start": 313,
    "end": 316
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 317,
    "end": 318
  },
  {
    "type": "String",
    "value": "\"b\"",
    "start": 319,
    "end": 322
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 322,
    "end": 323
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 324,
    "end": 325
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 326,
    "end": 327
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 327,
    "end": 328
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 329,
    "end": 330
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 331,
    "end": 332
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 332,
    "end": 333
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 334,
    "end": 335
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 336,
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
    "value": "enum",
    "start": 344,
    "end": 348
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 349,
    "end": 350
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 351,
    "end": 352
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 353,
    "end": 354
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 354,
    "end": 355
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 356,
    "end": 357
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 357,
    "end": 358
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 359,
    "end": 360
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 361,
    "end": 362
  },
  {
    "type": "Keyword",
    "value": "enum",
    "start": 363,
    "end": 367
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 368,
    "end": 369
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 370,
    "end": 371
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 372,
    "end": 373
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 374,
    "end": 375
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 376,
    "end": 379
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 379,
    "end": 380
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 381,
    "end": 382
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 383,
    "end": 384
  },
  {
    "type": "String",
    "value": "\"y\"",
    "start": 385,
    "end": 388
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 389,
    "end": 390
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 391,
    "end": 396
  },
  {
    "type": "Identifier",
    "value": "enums1",
    "start": 397,
    "end": 403
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 403,
    "end": 404
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 405,
    "end": 406
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 406,
    "end": 407
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 407,
    "end": 408
  },
  {
    "type": "Identifier",
    "value": "C",
    "start": 408,
    "end": 409
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 410,
    "end": 411
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 412,
    "end": 413
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 413,
    "end": 414
  },
  {
    "type": "Identifier",
    "value": "A",
    "start": 414,
    "end": 415
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 416,
    "end": 417
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 418,
    "end": 424
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 424,
    "end": 425
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 426,
    "end": 427
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 428,
    "end": 429
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 429,
    "end": 435
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 436,
    "end": 437
  },
  {
    "type": "String",
    "value": "\"q\"",
    "start": 438,
    "end": 441
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 441,
    "end": 442
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 443,
    "end": 444
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 445,
    "end": 450
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 450,
    "end": 451
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 452,
    "end": 457
  },
  {
    "type": "Identifier",
    "value": "enums2",
    "start": 458,
    "end": 464
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 464,
    "end": 465
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 466,
    "end": 467
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 467,
    "end": 468
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 468,
    "end": 469
  },
  {
    "type": "Identifier",
    "value": "Y",
    "start": 469,
    "end": 470
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 471,
    "end": 472
  },
  {
    "type": "Identifier",
    "value": "S",
    "start": 473,
    "end": 474
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 474,
    "end": 475
  },
  {
    "type": "Identifier",
    "value": "X",
    "start": 475,
    "end": 476
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 477,
    "end": 478
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 479,
    "end": 480
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 480,
    "end": 481
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 482,
    "end": 483
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 484,
    "end": 485
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 485,
    "end": 491
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 492,
    "end": 493
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 494,
    "end": 500
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 500,
    "end": 501
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 502,
    "end": 503
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 504,
    "end": 509
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 509,
    "end": 510
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 511,
    "end": 516
  },
  {
    "type": "Identifier",
    "value": "enums3",
    "start": 517,
    "end": 523
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 523,
    "end": 524
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 525,
    "end": 526
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 526,
    "end": 527
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 527,
    "end": 528
  },
  {
    "type": "Identifier",
    "value": "B",
    "start": 528,
    "end": 529
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 530,
    "end": 531
  },
  {
    "type": "String",
    "value": "\"k\"",
    "start": 532,
    "end": 535
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 535,
    "end": 536
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 537,
    "end": 538
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 539,
    "end": 540
  },
  {
    "type": "Identifier",
    "value": "E",
    "start": 540,
    "end": 541
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 542,
    "end": 543
  },
  {
    "type": "String",
    "value": "\"k\"",
    "start": 544,
    "end": 547
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 548,
    "end": 549
  },
  {
    "type": "String",
    "value": "\"m\"",
    "start": 550,
    "end": 553
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 553,
    "end": 554
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 555,
    "end": 556
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 557,
    "end": 562
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 562,
    "end": 563
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 565,
    "end": 572
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 573,
    "end": 578
  },
  {
    "type": "Identifier",
    "value": "s1",
    "start": 579,
    "end": 581
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 581,
    "end": 582
  },
  {
    "type": "Identifier",
    "value": "unique",
    "start": 583,
    "end": 589
  },
  {
    "type": "Identifier",
    "value": "symbol",
    "start": 590,
    "end": 596
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 596,
    "end": 597
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 598,
    "end": 605
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 606,
    "end": 611
  },
  {
    "type": "Identifier",
    "value": "s2",
    "start": 612,
    "end": 614
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 614,
    "end": 615
  },
  {
    "type": "Identifier",
    "value": "unique",
    "start": 616,
    "end": 622
  },
  {
    "type": "Identifier",
    "value": "symbol",
    "start": 623,
    "end": 629
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 629,
    "end": 630
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 631,
    "end": 636
  },
  {
    "type": "Identifier",
    "value": "symbols",
    "start": 637,
    "end": 644
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 644,
    "end": 645
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 646,
    "end": 647
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 647,
    "end": 653
  },
  {
    "type": "Identifier",
    "value": "s2",
    "start": 654,
    "end": 656
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 657,
    "end": 658
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 659,
    "end": 665
  },
  {
    "type": "Identifier",
    "value": "s1",
    "start": 666,
    "end": 668
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 669,
    "end": 670
  },
  {
    "type": "String",
    "value": "\"k\"",
    "start": 671,
    "end": 674
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 674,
    "end": 675
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 676,
    "end": 677
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 678,
    "end": 679
  },
  {
    "type": "Identifier",
    "value": "symbol",
    "start": 679,
    "end": 685
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 686,
    "end": 687
  },
  {
    "type": "String",
    "value": "\"k\"",
    "start": 688,
    "end": 691
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 692,
    "end": 693
  },
  {
    "type": "String",
    "value": "\"q\"",
    "start": 694,
    "end": 697
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 697,
    "end": 698
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 699,
    "end": 700
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 701,
    "end": 706
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 706,
    "end": 707
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 709,
    "end": 713
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 714,
    "end": 715
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 716,
    "end": 717
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 718,
    "end": 719
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 720,
    "end": 721
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 721,
    "end": 722
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 722,
    "end": 723
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 724,
    "end": 727
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 728,
    "end": 729
  },
  {
    "type": "String",
    "value": "\"y\"",
    "start": 730,
    "end": 733
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 733,
    "end": 734
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 735,
    "end": 736
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 736,
    "end": 737
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 737,
    "end": 738
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 739,
    "end": 742
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 743,
    "end": 744
  },
  {
    "type": "String",
    "value": "\"z\"",
    "start": 745,
    "end": 748
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 749,
    "end": 750
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 750,
    "end": 751
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 752,
    "end": 759
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 760,
    "end": 765
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 766,
    "end": 767
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 767,
    "end": 768
  },
  {
    "type": "Identifier",
    "value": "P",
    "start": 769,
    "end": 770
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 770,
    "end": 771
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 772,
    "end": 776
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 777,
    "end": 778
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 779,
    "end": 780
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 781,
    "end": 787
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 788,
    "end": 789
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 789,
    "end": 790
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 790,
    "end": 791
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 791,
    "end": 792
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 793,
    "end": 800
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 801,
    "end": 809
  },
  {
    "type": "Identifier",
    "value": "id",
    "start": 810,
    "end": 812
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 812,
    "end": 813
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 813,
    "end": 814
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 814,
    "end": 815
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 815,
    "end": 816
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 816,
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
    "value": "T",
    "start": 819,
    "end": 820
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 820,
    "end": 821
  },
  {
    "type": "Punctuator",
    "value": ":",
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
    "type": "Punctuator",
    "value": ";",
    "start": 824,
    "end": 825
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 826,
    "end": 831
  },
  {
    "type": "Identifier",
    "value": "missing1",
    "start": 832,
    "end": 840
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 841,
    "end": 842
  },
  {
    "type": "Identifier",
    "value": "id",
    "start": 843,
    "end": 845
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 845,
    "end": 846
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 846,
    "end": 847
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 848,
    "end": 849
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 850,
    "end": 851
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 851,
    "end": 854
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 855,
    "end": 856
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 857,
    "end": 866
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 866,
    "end": 867
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 867,
    "end": 868
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 868,
    "end": 869
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 869,
    "end": 878
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 878,
    "end": 879
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 879,
    "end": 880
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 881,
    "end": 886
  },
  {
    "type": "Identifier",
    "value": "missing2",
    "start": 887,
    "end": 895
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 895,
    "end": 896
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 897,
    "end": 898
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 899,
    "end": 900
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 900,
    "end": 901
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 901,
    "end": 902
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 903,
    "end": 906
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 907,
    "end": 908
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 909,
    "end": 910
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 911,
    "end": 912
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 913,
    "end": 914
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 914,
    "end": 915
  },
  {
    "type": "Identifier",
    "value": "missing1",
    "start": 916,
    "end": 924
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 925,
    "end": 926
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 926,
    "end": 927
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 928,
    "end": 933
  },
  {
    "type": "Identifier",
    "value": "missing3",
    "start": 934,
    "end": 942
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 942,
    "end": 943
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 944,
    "end": 945
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 946,
    "end": 947
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 947,
    "end": 948
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 948,
    "end": 949
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 950,
    "end": 953
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 954,
    "end": 955
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 956,
    "end": 957
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 958,
    "end": 959
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 960,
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
    "type": "Identifier",
    "value": "as",
    "start": 973,
    "end": 975
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 976,
    "end": 977
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 977,
    "end": 980
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 981,
    "end": 982
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 983,
    "end": 992
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 992,
    "end": 993
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 994,
    "end": 995
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 996,
    "end": 997
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 998,
    "end": 999
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 999,
    "end": 1000
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1001,
    "end": 1006
  },
  {
    "type": "Identifier",
    "value": "missing4",
    "start": 1007,
    "end": 1015
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1015,
    "end": 1016
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1017,
    "end": 1018
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1019,
    "end": 1020
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1020,
    "end": 1021
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1021,
    "end": 1022
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1023,
    "end": 1026
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1027,
    "end": 1028
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1029,
    "end": 1030
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1031,
    "end": 1032
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1033,
    "end": 1034
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1034,
    "end": 1035
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1036,
    "end": 1045
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 1046,
    "end": 1048
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 1049,
    "end": 1050
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1051,
    "end": 1052
  },
  {
    "type": "Keyword",
    "value": "typeof",
    "start": 1053,
    "end": 1059
  },
  {
    "type": "Identifier",
    "value": "p",
    "start": 1060,
    "end": 1061
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1061,
    "end": 1062
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1062,
    "end": 1063
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1064,
    "end": 1065
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1065,
    "end": 1066
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1067,
    "end": 1072
  },
  {
    "type": "Identifier",
    "value": "missing5",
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
    "type": "Punctuator",
    "value": "{",
    "start": 1083,
    "end": 1084
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1085,
    "end": 1086
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1086,
    "end": 1087
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1087,
    "end": 1088
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1089,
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
    "value": "=",
    "start": 1095,
    "end": 1096
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1097,
    "end": 1098
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1099,
    "end": 1100
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1100,
    "end": 1101
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1102,
    "end": 1111
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 1112,
    "end": 1114
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 1115,
    "end": 1116
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1117,
    "end": 1118
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1119,
    "end": 1120
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1120,
    "end": 1123
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1124,
    "end": 1125
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1126,
    "end": 1135
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1135,
    "end": 1136
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1137,
    "end": 1138
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1139,
    "end": 1140
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1140,
    "end": 1143
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1144,
    "end": 1145
  },
  {
    "type": "String",
    "value": "\"y\"",
    "start": 1146,
    "end": 1149
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1150,
    "end": 1151
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1152,
    "end": 1161
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1161,
    "end": 1162
  },
  {
    "type": "Punctuator",
    "value": "}",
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
    "type": "Keyword",
    "value": "const",
    "start": 1166,
    "end": 1171
  },
  {
    "type": "Identifier",
    "value": "missing6",
    "start": 1172,
    "end": 1180
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1180,
    "end": 1181
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1182,
    "end": 1183
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1183,
    "end": 1192
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1193,
    "end": 1194
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1195,
    "end": 1196
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1196,
    "end": 1197
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1198,
    "end": 1199
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1200,
    "end": 1201
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1201,
    "end": 1207
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1208,
    "end": 1209
  },
  {
    "type": "Null",
    "value": "null",
    "start": 1210,
    "end": 1214
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1214,
    "end": 1215
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1216,
    "end": 1217
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 1218,
    "end": 1223
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1223,
    "end": 1224
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1225,
    "end": 1232
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1233,
    "end": 1238
  },
  {
    "type": "Identifier",
    "value": "left",
    "start": 1239,
    "end": 1243
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1243,
    "end": 1244
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1245,
    "end": 1246
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1247,
    "end": 1248
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1248,
    "end": 1249
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1250,
    "end": 1253
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1254,
    "end": 1255
  },
  {
    "type": "String",
    "value": "\"y\"",
    "start": 1256,
    "end": 1259
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1259,
    "end": 1260
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1261,
    "end": 1262
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1262,
    "end": 1263
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1264,
    "end": 1267
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1268,
    "end": 1269
  },
  {
    "type": "String",
    "value": "\"y\"",
    "start": 1270,
    "end": 1273
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1274,
    "end": 1275
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1275,
    "end": 1276
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1277,
    "end": 1284
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1285,
    "end": 1290
  },
  {
    "type": "Identifier",
    "value": "right",
    "start": 1291,
    "end": 1296
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1296,
    "end": 1297
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1298,
    "end": 1299
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1300,
    "end": 1301
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1301,
    "end": 1302
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1302,
    "end": 1303
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 1304,
    "end": 1305
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1306,
    "end": 1307
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1308,
    "end": 1309
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1309,
    "end": 1312
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1313,
    "end": 1314
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1315,
    "end": 1324
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1324,
    "end": 1325
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1325,
    "end": 1326
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1327,
    "end": 1328
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1328,
    "end": 1329
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1329,
    "end": 1330
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1331,
    "end": 1332
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1332,
    "end": 1335
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1336,
    "end": 1337
  },
  {
    "type": "Identifier",
    "value": "undefined",
    "start": 1338,
    "end": 1347
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1347,
    "end": 1348
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1349,
    "end": 1350
  },
  {
    "type": "Identifier",
    "value": "M",
    "start": 1351,
    "end": 1352
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1353,
    "end": 1354
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1354,
    "end": 1355
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1356,
    "end": 1361
  },
  {
    "type": "Identifier",
    "value": "spread",
    "start": 1362,
    "end": 1368
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1369,
    "end": 1370
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 1371,
    "end": 1372
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 1373,
    "end": 1376
  },
  {
    "type": "Identifier",
    "value": "left",
    "start": 1376,
    "end": 1380
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 1380,
    "end": 1381
  },
  {
    "type": "Punctuator",
    "value": "...",
    "start": 1382,
    "end": 1385
  },
  {
    "type": "Identifier",
    "value": "right",
    "start": 1385,
    "end": 1390
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 1391,
    "end": 1392
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1392,
    "end": 1393
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1394,
    "end": 1399
  },
  {
    "type": "Identifier",
    "value": "spreadA",
    "start": 1400,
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
    "value": "number",
    "start": 1409,
    "end": 1415
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1416,
    "end": 1417
  },
  {
    "type": "Identifier",
    "value": "spread",
    "start": 1418,
    "end": 1424
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1424,
    "end": 1425
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 1425,
    "end": 1426
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1426,
    "end": 1427
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1428,
    "end": 1433
  },
  {
    "type": "Identifier",
    "value": "spreadB",
    "start": 1434,
    "end": 1441
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1441,
    "end": 1442
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1443,
    "end": 1449
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1450,
    "end": 1451
  },
  {
    "type": "Identifier",
    "value": "spread",
    "start": 1452,
    "end": 1458
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 1458,
    "end": 1459
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 1459,
    "end": 1460
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1460,
    "end": 1461
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1463,
    "end": 1467
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1468,
    "end": 1469
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1470,
    "end": 1471
  },
  {
    "type": "String",
    "value": "\"0\"",
    "start": 1472,
    "end": 1475
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1476,
    "end": 1477
  },
  {
    "type": "String",
    "value": "\"1\"",
    "start": 1478,
    "end": 1481
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1482,
    "end": 1483
  },
  {
    "type": "String",
    "value": "\"2\"",
    "start": 1484,
    "end": 1487
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1488,
    "end": 1489
  },
  {
    "type": "String",
    "value": "\"3\"",
    "start": 1490,
    "end": 1493
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1494,
    "end": 1495
  },
  {
    "type": "String",
    "value": "\"4\"",
    "start": 1496,
    "end": 1499
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1500,
    "end": 1501
  },
  {
    "type": "String",
    "value": "\"5\"",
    "start": 1502,
    "end": 1505
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1506,
    "end": 1507
  },
  {
    "type": "String",
    "value": "\"6\"",
    "start": 1508,
    "end": 1511
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1512,
    "end": 1513
  },
  {
    "type": "String",
    "value": "\"7\"",
    "start": 1514,
    "end": 1517
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1518,
    "end": 1519
  },
  {
    "type": "String",
    "value": "\"8\"",
    "start": 1520,
    "end": 1523
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1524,
    "end": 1525
  },
  {
    "type": "String",
    "value": "\"9\"",
    "start": 1526,
    "end": 1529
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1529,
    "end": 1530
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1531,
    "end": 1535
  },
  {
    "type": "Identifier",
    "value": "K3",
    "start": 1536,
    "end": 1538
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1539,
    "end": 1540
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 1541,
    "end": 1544
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1544,
    "end": 1545
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1545,
    "end": 1548
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1548,
    "end": 1549
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1549,
    "end": 1552
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1552,
    "end": 1553
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1553,
    "end": 1555
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1555,
    "end": 1556
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1557,
    "end": 1561
  },
  {
    "type": "Identifier",
    "value": "K3Five",
    "start": 1562,
    "end": 1568
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1569,
    "end": 1570
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 1571,
    "end": 1574
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1574,
    "end": 1575
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1575,
    "end": 1578
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1578,
    "end": 1579
  },
  {
    "type": "Template",
    "value": "}5`",
    "start": 1579,
    "end": 1582
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1582,
    "end": 1583
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1584,
    "end": 1588
  },
  {
    "type": "Identifier",
    "value": "K3Odd",
    "start": 1589,
    "end": 1594
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1595,
    "end": 1596
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 1597,
    "end": 1600
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1600,
    "end": 1601
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1601,
    "end": 1604
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1604,
    "end": 1605
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1605,
    "end": 1608
  },
  {
    "type": "String",
    "value": "\"1\"",
    "start": 1608,
    "end": 1611
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1612,
    "end": 1613
  },
  {
    "type": "String",
    "value": "\"3\"",
    "start": 1614,
    "end": 1617
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1618,
    "end": 1619
  },
  {
    "type": "String",
    "value": "\"5\"",
    "start": 1620,
    "end": 1623
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1624,
    "end": 1625
  },
  {
    "type": "String",
    "value": "\"7\"",
    "start": 1626,
    "end": 1629
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1630,
    "end": 1631
  },
  {
    "type": "String",
    "value": "\"9\"",
    "start": 1632,
    "end": 1635
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1635,
    "end": 1637
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1637,
    "end": 1638
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1639,
    "end": 1644
  },
  {
    "type": "Identifier",
    "value": "large1",
    "start": 1645,
    "end": 1651
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1651,
    "end": 1652
  },
  {
    "type": "Identifier",
    "value": "K3",
    "start": 1653,
    "end": 1655
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1656,
    "end": 1657
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1658,
    "end": 1659
  },
  {
    "type": "Identifier",
    "value": "K3Five",
    "start": 1659,
    "end": 1665
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1666,
    "end": 1667
  },
  {
    "type": "Numeric",
    "value": "7",
    "start": 1668,
    "end": 1669
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1670,
    "end": 1671
  },
  {
    "type": "String",
    "value": "\"x\"",
    "start": 1672,
    "end": 1675
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1675,
    "end": 1676
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1677,
    "end": 1678
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 1679,
    "end": 1684
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1684,
    "end": 1685
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1686,
    "end": 1691
  },
  {
    "type": "Identifier",
    "value": "large2",
    "start": 1692,
    "end": 1698
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1698,
    "end": 1699
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1700,
    "end": 1701
  },
  {
    "type": "Identifier",
    "value": "K3",
    "start": 1701,
    "end": 1703
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1704,
    "end": 1705
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1706,
    "end": 1707
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1707,
    "end": 1708
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1709,
    "end": 1710
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1711,
    "end": 1712
  },
  {
    "type": "Identifier",
    "value": "K3Odd",
    "start": 1712,
    "end": 1717
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1718,
    "end": 1719
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1720,
    "end": 1726
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1726,
    "end": 1727
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1728,
    "end": 1729
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1730,
    "end": 1731
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 1731,
    "end": 1734
  },
  {
    "type": "String",
    "value": "\"1\"",
    "start": 1734,
    "end": 1737
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1738,
    "end": 1739
  },
  {
    "type": "String",
    "value": "\"2\"",
    "start": 1740,
    "end": 1743
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1743,
    "end": 1746
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1746,
    "end": 1747
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1747,
    "end": 1750
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1750,
    "end": 1751
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1751,
    "end": 1753
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1754,
    "end": 1755
  },
  {
    "type": "Numeric",
    "value": "2",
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
    "value": "=",
    "start": 1759,
    "end": 1760
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 1761,
    "end": 1766
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1766,
    "end": 1767
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1768,
    "end": 1773
  },
  {
    "type": "Identifier",
    "value": "large3",
    "start": 1774,
    "end": 1780
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1780,
    "end": 1781
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1782,
    "end": 1783
  },
  {
    "type": "Identifier",
    "value": "K3",
    "start": 1783,
    "end": 1785
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1786,
    "end": 1787
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 1788,
    "end": 1789
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1789,
    "end": 1790
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1791,
    "end": 1792
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1793,
    "end": 1794
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1794,
    "end": 1800
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1801,
    "end": 1802
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 1803,
    "end": 1804
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1804,
    "end": 1805
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1806,
    "end": 1807
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1808,
    "end": 1809
  },
  {
    "type": "Template",
    "value": "`9${",
    "start": 1809,
    "end": 1813
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1813,
    "end": 1814
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1814,
    "end": 1817
  },
  {
    "type": "Identifier",
    "value": "D",
    "start": 1817,
    "end": 1818
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1818,
    "end": 1820
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 1821,
    "end": 1822
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1823,
    "end": 1829
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1829,
    "end": 1830
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1831,
    "end": 1832
  },
  {
    "type": "String",
    "value": "\"zzz\"",
    "start": 1833,
    "end": 1838
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1838,
    "end": 1839
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1840,
    "end": 1844
  },
  {
    "type": "Identifier",
    "value": "BigOk",
    "start": 1845,
    "end": 1850
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1851,
    "end": 1852
  },
  {
    "type": "Identifier",
    "value": "K3",
    "start": 1853,
    "end": 1855
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1856,
    "end": 1857
  },
  {
    "type": "Identifier",
    "value": "K3Odd",
    "start": 1858,
    "end": 1863
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1864,
    "end": 1871
  },
  {
    "type": "Identifier",
    "value": "K3Odd",
    "start": 1872,
    "end": 1877
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1878,
    "end": 1879
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 1880,
    "end": 1881
  },
  {
    "type": "Identifier",
    "value": "K3Odd",
    "start": 1881,
    "end": 1886
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 1887,
    "end": 1894
  },
  {
    "type": "Identifier",
    "value": "K3",
    "start": 1895,
    "end": 1897
  },
  {
    "type": "Punctuator",
    "value": "&",
    "start": 1898,
    "end": 1899
  },
  {
    "type": "Identifier",
    "value": "K3Odd",
    "start": 1900,
    "end": 1905
  },
  {
    "type": "Punctuator",
    "value": "?",
    "start": 1906,
    "end": 1907
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 1908,
    "end": 1912
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1913,
    "end": 1914
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1915,
    "end": 1920
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 1920,
    "end": 1921
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1922,
    "end": 1923
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1924,
    "end": 1929
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1929,
    "end": 1930
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1931,
    "end": 1936
  },
  {
    "type": "Identifier",
    "value": "bigOk",
    "start": 1937,
    "end": 1942
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1942,
    "end": 1943
  },
  {
    "type": "Identifier",
    "value": "BigOk",
    "start": 1944,
    "end": 1949
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1950,
    "end": 1951
  },
  {
    "type": "Boolean",
    "value": "false",
    "start": 1952,
    "end": 1957
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1957,
    "end": 1958
  }
]
```
