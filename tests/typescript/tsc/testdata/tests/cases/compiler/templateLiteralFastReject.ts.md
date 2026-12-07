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
        "name": "PrefixSuffix",
        "optional": false,
        "typeAnnotation": null,
        "start": 41,
        "end": 53
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "pre-",
              "cooked": "pre-"
            },
            "tail": false,
            "start": 56,
            "end": 63
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "-suf",
              "cooked": "-suf"
            },
            "tail": true,
            "start": 69,
            "end": 75
          }
        ],
        "types": [
          {
            "type": "TSStringKeyword",
            "start": 63,
            "end": 69
          }
        ],
        "start": 56,
        "end": 75
      },
      "declare": false,
      "start": 36,
      "end": 76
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
            "name": "ps1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "PrefixSuffix",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 88,
                  "end": 100
                },
                "typeArguments": null,
                "start": 88,
                "end": 100
              },
              "start": 86,
              "end": 100
            },
            "start": 83,
            "end": 100
          },
          "init": {
            "type": "Literal",
            "value": "pre-ok-suf",
            "raw": "\"pre-ok-suf\"",
            "start": 103,
            "end": 115
          },
          "definite": false,
          "start": 83,
          "end": 115
        }
      ],
      "declare": false,
      "start": 77,
      "end": 116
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
            "name": "ps2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "PrefixSuffix",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 128,
                  "end": 140
                },
                "typeArguments": null,
                "start": 128,
                "end": 140
              },
              "start": 126,
              "end": 140
            },
            "start": 123,
            "end": 140
          },
          "init": {
            "type": "Literal",
            "value": "pre--suf",
            "raw": "\"pre--suf\"",
            "start": 143,
            "end": 153
          },
          "definite": false,
          "start": 123,
          "end": 153
        }
      ],
      "declare": false,
      "start": 117,
      "end": 154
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
            "name": "ps3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "PrefixSuffix",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 166,
                  "end": 178
                },
                "typeArguments": null,
                "start": 166,
                "end": 178
              },
              "start": 164,
              "end": 178
            },
            "start": 161,
            "end": 178
          },
          "init": {
            "type": "Literal",
            "value": "bad-ok-suf",
            "raw": "\"bad-ok-suf\"",
            "start": 181,
            "end": 193
          },
          "definite": false,
          "start": 161,
          "end": 193
        }
      ],
      "declare": false,
      "start": 155,
      "end": 194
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
            "name": "ps4",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "PrefixSuffix",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 215,
                  "end": 227
                },
                "typeArguments": null,
                "start": 215,
                "end": 227
              },
              "start": 213,
              "end": 227
            },
            "start": 210,
            "end": 227
          },
          "init": {
            "type": "Literal",
            "value": "pre-ok-bad",
            "raw": "\"pre-ok-bad\"",
            "start": 230,
            "end": 242
          },
          "definite": false,
          "start": 210,
          "end": 242
        }
      ],
      "declare": false,
      "start": 204,
      "end": 243
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "OverlapEnds",
        "optional": false,
        "typeAnnotation": null,
        "start": 291,
        "end": 302
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "ab",
              "cooked": "ab"
            },
            "tail": false,
            "start": 305,
            "end": 310
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "ba",
              "cooked": "ba"
            },
            "tail": true,
            "start": 316,
            "end": 320
          }
        ],
        "types": [
          {
            "type": "TSStringKeyword",
            "start": 310,
            "end": 316
          }
        ],
        "start": 305,
        "end": 320
      },
      "declare": false,
      "start": 286,
      "end": 321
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
            "name": "oe1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OverlapEnds",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 333,
                  "end": 344
                },
                "typeArguments": null,
                "start": 333,
                "end": 344
              },
              "start": 331,
              "end": 344
            },
            "start": 328,
            "end": 344
          },
          "init": {
            "type": "Literal",
            "value": "abba",
            "raw": "\"abba\"",
            "start": 347,
            "end": 353
          },
          "definite": false,
          "start": 328,
          "end": 353
        }
      ],
      "declare": false,
      "start": 322,
      "end": 354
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
            "name": "oe2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OverlapEnds",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 366,
                  "end": 377
                },
                "typeArguments": null,
                "start": 366,
                "end": 377
              },
              "start": 364,
              "end": 377
            },
            "start": 361,
            "end": 377
          },
          "init": {
            "type": "Literal",
            "value": "abxba",
            "raw": "\"abxba\"",
            "start": 380,
            "end": 387
          },
          "definite": false,
          "start": 361,
          "end": 387
        }
      ],
      "declare": false,
      "start": 355,
      "end": 388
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
            "name": "oe3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OverlapEnds",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 400,
                  "end": 411
                },
                "typeArguments": null,
                "start": 400,
                "end": 411
              },
              "start": 398,
              "end": 411
            },
            "start": 395,
            "end": 411
          },
          "init": {
            "type": "Literal",
            "value": "aba",
            "raw": "\"aba\"",
            "start": 414,
            "end": 419
          },
          "definite": false,
          "start": 395,
          "end": 419
        }
      ],
      "declare": false,
      "start": 389,
      "end": 420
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
            "name": "oe4",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OverlapEnds",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 441,
                  "end": 452
                },
                "typeArguments": null,
                "start": 441,
                "end": 452
              },
              "start": 439,
              "end": 452
            },
            "start": 436,
            "end": 452
          },
          "init": {
            "type": "Literal",
            "value": "ab",
            "raw": "\"ab\"",
            "start": 455,
            "end": 459
          },
          "definite": false,
          "start": 436,
          "end": 459
        }
      ],
      "declare": false,
      "start": 430,
      "end": 460
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "MultiMid",
        "optional": false,
        "typeAnnotation": null,
        "start": 551,
        "end": 559
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "a",
              "cooked": "a"
            },
            "tail": false,
            "start": 562,
            "end": 566
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "b",
              "cooked": "b"
            },
            "tail": false,
            "start": 572,
            "end": 576
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "c",
              "cooked": "c"
            },
            "tail": false,
            "start": 582,
            "end": 586
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "d",
              "cooked": "d"
            },
            "tail": true,
            "start": 592,
            "end": 595
          }
        ],
        "types": [
          {
            "type": "TSStringKeyword",
            "start": 566,
            "end": 572
          },
          {
            "type": "TSStringKeyword",
            "start": 576,
            "end": 582
          },
          {
            "type": "TSStringKeyword",
            "start": 586,
            "end": 592
          }
        ],
        "start": 562,
        "end": 595
      },
      "declare": false,
      "start": 546,
      "end": 596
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
            "name": "mm1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "MultiMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 608,
                  "end": 616
                },
                "typeArguments": null,
                "start": 608,
                "end": 616
              },
              "start": 606,
              "end": 616
            },
            "start": 603,
            "end": 616
          },
          "init": {
            "type": "Literal",
            "value": "abcd",
            "raw": "\"abcd\"",
            "start": 619,
            "end": 625
          },
          "definite": false,
          "start": 603,
          "end": 625
        }
      ],
      "declare": false,
      "start": 597,
      "end": 626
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
            "name": "mm2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "MultiMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 638,
                  "end": 646
                },
                "typeArguments": null,
                "start": 638,
                "end": 646
              },
              "start": 636,
              "end": 646
            },
            "start": 633,
            "end": 646
          },
          "init": {
            "type": "Literal",
            "value": "a1b2c3d",
            "raw": "\"a1b2c3d\"",
            "start": 649,
            "end": 658
          },
          "definite": false,
          "start": 633,
          "end": 658
        }
      ],
      "declare": false,
      "start": 627,
      "end": 659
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
            "name": "mm3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "MultiMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 671,
                  "end": 679
                },
                "typeArguments": null,
                "start": 671,
                "end": 679
              },
              "start": 669,
              "end": 679
            },
            "start": 666,
            "end": 679
          },
          "init": {
            "type": "Literal",
            "value": "acbd",
            "raw": "\"acbd\"",
            "start": 682,
            "end": 688
          },
          "definite": false,
          "start": 666,
          "end": 688
        }
      ],
      "declare": false,
      "start": 660,
      "end": 689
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
            "name": "mm4",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "MultiMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 724,
                  "end": 732
                },
                "typeArguments": null,
                "start": 724,
                "end": 732
              },
              "start": 722,
              "end": 732
            },
            "start": 719,
            "end": 732
          },
          "init": {
            "type": "Literal",
            "value": "abd",
            "raw": "\"abd\"",
            "start": 735,
            "end": 740
          },
          "definite": false,
          "start": 719,
          "end": 740
        }
      ],
      "declare": false,
      "start": 713,
      "end": 741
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
            "name": "mm5",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "MultiMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 783,
                  "end": 791
                },
                "typeArguments": null,
                "start": 783,
                "end": 791
              },
              "start": 781,
              "end": 791
            },
            "start": 778,
            "end": 791
          },
          "init": {
            "type": "Literal",
            "value": "acd",
            "raw": "\"acd\"",
            "start": 794,
            "end": 799
          },
          "definite": false,
          "start": 778,
          "end": 799
        }
      ],
      "declare": false,
      "start": 772,
      "end": 800
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "OverlapMid",
        "optional": false,
        "typeAnnotation": null,
        "start": 837,
        "end": 847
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
            "start": 850,
            "end": 853
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "ab",
              "cooked": "ab"
            },
            "tail": false,
            "start": 859,
            "end": 864
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "bc",
              "cooked": "bc"
            },
            "tail": false,
            "start": 870,
            "end": 875
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": true,
            "start": 881,
            "end": 883
          }
        ],
        "types": [
          {
            "type": "TSStringKeyword",
            "start": 853,
            "end": 859
          },
          {
            "type": "TSStringKeyword",
            "start": 864,
            "end": 870
          },
          {
            "type": "TSStringKeyword",
            "start": 875,
            "end": 881
          }
        ],
        "start": 850,
        "end": 883
      },
      "declare": false,
      "start": 832,
      "end": 884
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
            "name": "om1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OverlapMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 896,
                  "end": 906
                },
                "typeArguments": null,
                "start": 896,
                "end": 906
              },
              "start": 894,
              "end": 906
            },
            "start": 891,
            "end": 906
          },
          "init": {
            "type": "Literal",
            "value": "abbc",
            "raw": "\"abbc\"",
            "start": 909,
            "end": 915
          },
          "definite": false,
          "start": 891,
          "end": 915
        }
      ],
      "declare": false,
      "start": 885,
      "end": 916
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
            "name": "om2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OverlapMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 928,
                  "end": 938
                },
                "typeArguments": null,
                "start": 928,
                "end": 938
              },
              "start": 926,
              "end": 938
            },
            "start": 923,
            "end": 938
          },
          "init": {
            "type": "Literal",
            "value": "xab1bcy",
            "raw": "\"xab1bcy\"",
            "start": 941,
            "end": 950
          },
          "definite": false,
          "start": 923,
          "end": 950
        }
      ],
      "declare": false,
      "start": 917,
      "end": 951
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
            "name": "om3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OverlapMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 963,
                  "end": 973
                },
                "typeArguments": null,
                "start": 963,
                "end": 973
              },
              "start": 961,
              "end": 973
            },
            "start": 958,
            "end": 973
          },
          "init": {
            "type": "Literal",
            "value": "abc",
            "raw": "\"abc\"",
            "start": 976,
            "end": 981
          },
          "definite": false,
          "start": 958,
          "end": 981
        }
      ],
      "declare": false,
      "start": 952,
      "end": 982
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "OrderMid",
        "optional": false,
        "typeAnnotation": null,
        "start": 1041,
        "end": 1049
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "a",
              "cooked": "a"
            },
            "tail": false,
            "start": 1052,
            "end": 1056
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "b",
              "cooked": "b"
            },
            "tail": false,
            "start": 1062,
            "end": 1066
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "c",
              "cooked": "c"
            },
            "tail": true,
            "start": 1072,
            "end": 1075
          }
        ],
        "types": [
          {
            "type": "TSStringKeyword",
            "start": 1056,
            "end": 1062
          },
          {
            "type": "TSStringKeyword",
            "start": 1066,
            "end": 1072
          }
        ],
        "start": 1052,
        "end": 1075
      },
      "declare": false,
      "start": 1036,
      "end": 1076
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
            "name": "ord1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OrderMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1089,
                  "end": 1097
                },
                "typeArguments": null,
                "start": 1089,
                "end": 1097
              },
              "start": 1087,
              "end": 1097
            },
            "start": 1083,
            "end": 1097
          },
          "init": {
            "type": "Literal",
            "value": "abc",
            "raw": "\"abc\"",
            "start": 1100,
            "end": 1105
          },
          "definite": false,
          "start": 1083,
          "end": 1105
        }
      ],
      "declare": false,
      "start": 1077,
      "end": 1106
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
            "name": "ord2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "OrderMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1119,
                  "end": 1127
                },
                "typeArguments": null,
                "start": 1119,
                "end": 1127
              },
              "start": 1117,
              "end": 1127
            },
            "start": 1113,
            "end": 1127
          },
          "init": {
            "type": "Literal",
            "value": "acb",
            "raw": "\"acb\"",
            "start": 1130,
            "end": 1135
          },
          "definite": false,
          "start": 1113,
          "end": 1135
        }
      ],
      "declare": false,
      "start": 1107,
      "end": 1136
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "EmptyMid",
        "optional": false,
        "typeAnnotation": null,
        "start": 1174,
        "end": 1182
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "a",
              "cooked": "a"
            },
            "tail": false,
            "start": 1185,
            "end": 1189
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1195,
            "end": 1198
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "b",
              "cooked": "b"
            },
            "tail": true,
            "start": 1204,
            "end": 1207
          }
        ],
        "types": [
          {
            "type": "TSStringKeyword",
            "start": 1189,
            "end": 1195
          },
          {
            "type": "TSStringKeyword",
            "start": 1198,
            "end": 1204
          }
        ],
        "start": 1185,
        "end": 1207
      },
      "declare": false,
      "start": 1169,
      "end": 1208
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
            "name": "em1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "EmptyMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1220,
                  "end": 1228
                },
                "typeArguments": null,
                "start": 1220,
                "end": 1228
              },
              "start": 1218,
              "end": 1228
            },
            "start": 1215,
            "end": 1228
          },
          "init": {
            "type": "Literal",
            "value": "axb",
            "raw": "\"axb\"",
            "start": 1231,
            "end": 1236
          },
          "definite": false,
          "start": 1215,
          "end": 1236
        }
      ],
      "declare": false,
      "start": 1209,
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
            "name": "em2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "EmptyMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1249,
                  "end": 1257
                },
                "typeArguments": null,
                "start": 1249,
                "end": 1257
              },
              "start": 1247,
              "end": 1257
            },
            "start": 1244,
            "end": 1257
          },
          "init": {
            "type": "Literal",
            "value": "ab",
            "raw": "\"ab\"",
            "start": 1260,
            "end": 1264
          },
          "definite": false,
          "start": 1244,
          "end": 1264
        }
      ],
      "declare": false,
      "start": 1238,
      "end": 1265
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "EmptyAndNonEmptyMid",
        "optional": false,
        "typeAnnotation": null,
        "start": 1324,
        "end": 1343
      },
      "typeParameters": null,
      "typeAnnotation": {
        "type": "TSTemplateLiteralType",
        "quasis": [
          {
            "type": "TemplateElement",
            "value": {
              "raw": "a",
              "cooked": "a"
            },
            "tail": false,
            "start": 1346,
            "end": 1350
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "",
              "cooked": ""
            },
            "tail": false,
            "start": 1356,
            "end": 1359
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "x",
              "cooked": "x"
            },
            "tail": false,
            "start": 1365,
            "end": 1369
          },
          {
            "type": "TemplateElement",
            "value": {
              "raw": "b",
              "cooked": "b"
            },
            "tail": true,
            "start": 1375,
            "end": 1378
          }
        ],
        "types": [
          {
            "type": "TSStringKeyword",
            "start": 1350,
            "end": 1356
          },
          {
            "type": "TSStringKeyword",
            "start": 1359,
            "end": 1365
          },
          {
            "type": "TSStringKeyword",
            "start": 1369,
            "end": 1375
          }
        ],
        "start": 1346,
        "end": 1378
      },
      "declare": false,
      "start": 1319,
      "end": 1379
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
            "name": "enm1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "EmptyAndNonEmptyMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1392,
                  "end": 1411
                },
                "typeArguments": null,
                "start": 1392,
                "end": 1411
              },
              "start": 1390,
              "end": 1411
            },
            "start": 1386,
            "end": 1411
          },
          "init": {
            "type": "Literal",
            "value": "a1xb",
            "raw": "\"a1xb\"",
            "start": 1414,
            "end": 1420
          },
          "definite": false,
          "start": 1386,
          "end": 1420
        }
      ],
      "declare": false,
      "start": 1380,
      "end": 1421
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
            "name": "enm2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "EmptyAndNonEmptyMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1434,
                  "end": 1453
                },
                "typeArguments": null,
                "start": 1434,
                "end": 1453
              },
              "start": 1432,
              "end": 1453
            },
            "start": 1428,
            "end": 1453
          },
          "init": {
            "type": "Literal",
            "value": "axb",
            "raw": "\"axb\"",
            "start": 1456,
            "end": 1461
          },
          "definite": false,
          "start": 1428,
          "end": 1461
        }
      ],
      "declare": false,
      "start": 1422,
      "end": 1462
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
            "name": "enm3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "EmptyAndNonEmptyMid",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 1484,
                  "end": 1503
                },
                "typeArguments": null,
                "start": 1484,
                "end": 1503
              },
              "start": 1482,
              "end": 1503
            },
            "start": 1478,
            "end": 1503
          },
          "init": {
            "type": "Literal",
            "value": "a1b",
            "raw": "\"a1b\"",
            "start": 1506,
            "end": 1511
          },
          "definite": false,
          "start": 1478,
          "end": 1511
        }
      ],
      "declare": false,
      "start": 1472,
      "end": 1512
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
            "name": "tFooNum",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1604,
                    "end": 1611
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 1617,
                    "end": 1619
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 1611,
                    "end": 1617
                  }
                ],
                "start": 1604,
                "end": 1619
              },
              "start": 1602,
              "end": 1619
            },
            "start": 1595,
            "end": 1619
          },
          "init": null,
          "definite": false,
          "start": 1595,
          "end": 1619
        }
      ],
      "declare": true,
      "start": 1581,
      "end": 1620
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
            "name": "tBarNum",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "bar-",
                      "cooked": "bar-"
                    },
                    "tail": false,
                    "start": 1644,
                    "end": 1651
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 1657,
                    "end": 1659
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 1651,
                    "end": 1657
                  }
                ],
                "start": 1644,
                "end": 1659
              },
              "start": 1642,
              "end": 1659
            },
            "start": 1635,
            "end": 1659
          },
          "init": null,
          "definite": false,
          "start": 1635,
          "end": 1659
        }
      ],
      "declare": true,
      "start": 1621,
      "end": 1660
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
            "name": "tFooNumEnd",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1687,
                    "end": 1694
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "-end",
                      "cooked": "-end"
                    },
                    "tail": true,
                    "start": 1700,
                    "end": 1706
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 1694,
                    "end": 1700
                  }
                ],
                "start": 1687,
                "end": 1706
              },
              "start": 1685,
              "end": 1706
            },
            "start": 1675,
            "end": 1706
          },
          "init": null,
          "definite": false,
          "start": 1675,
          "end": 1706
        }
      ],
      "declare": true,
      "start": 1661,
      "end": 1707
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
            "name": "tFooNumBadEnd",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1737,
                    "end": 1744
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "-bad",
                      "cooked": "-bad"
                    },
                    "tail": true,
                    "start": 1750,
                    "end": 1756
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 1744,
                    "end": 1750
                  }
                ],
                "start": 1737,
                "end": 1756
              },
              "start": 1735,
              "end": 1756
            },
            "start": 1722,
            "end": 1756
          },
          "init": null,
          "definite": false,
          "start": 1722,
          "end": 1756
        }
      ],
      "declare": true,
      "start": 1708,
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
            "name": "assign1",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1774,
                    "end": 1781
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 1787,
                    "end": 1789
                  }
                ],
                "types": [
                  {
                    "type": "TSStringKeyword",
                    "start": 1781,
                    "end": 1787
                  }
                ],
                "start": 1774,
                "end": 1789
              },
              "start": 1772,
              "end": 1789
            },
            "start": 1765,
            "end": 1789
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "tFooNum",
            "optional": false,
            "typeAnnotation": null,
            "start": 1792,
            "end": 1799
          },
          "definite": false,
          "start": 1765,
          "end": 1799
        }
      ],
      "declare": false,
      "start": 1759,
      "end": 1800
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
            "name": "assign2",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1816,
                    "end": 1823
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 1829,
                    "end": 1831
                  }
                ],
                "types": [
                  {
                    "type": "TSStringKeyword",
                    "start": 1823,
                    "end": 1829
                  }
                ],
                "start": 1816,
                "end": 1831
              },
              "start": 1814,
              "end": 1831
            },
            "start": 1807,
            "end": 1831
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "tBarNum",
            "optional": false,
            "typeAnnotation": null,
            "start": 1834,
            "end": 1841
          },
          "definite": false,
          "start": 1807,
          "end": 1841
        }
      ],
      "declare": false,
      "start": 1801,
      "end": 1842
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
            "name": "assign3",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1867,
                    "end": 1874
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "-end",
                      "cooked": "-end"
                    },
                    "tail": true,
                    "start": 1880,
                    "end": 1886
                  }
                ],
                "types": [
                  {
                    "type": "TSStringKeyword",
                    "start": 1874,
                    "end": 1880
                  }
                ],
                "start": 1867,
                "end": 1886
              },
              "start": 1865,
              "end": 1886
            },
            "start": 1858,
            "end": 1886
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "tFooNumEnd",
            "optional": false,
            "typeAnnotation": null,
            "start": 1889,
            "end": 1899
          },
          "definite": false,
          "start": 1858,
          "end": 1899
        }
      ],
      "declare": false,
      "start": 1852,
      "end": 1900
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
            "name": "assign4",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1916,
                    "end": 1923
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "-end",
                      "cooked": "-end"
                    },
                    "tail": true,
                    "start": 1929,
                    "end": 1935
                  }
                ],
                "types": [
                  {
                    "type": "TSStringKeyword",
                    "start": 1923,
                    "end": 1929
                  }
                ],
                "start": 1916,
                "end": 1935
              },
              "start": 1914,
              "end": 1935
            },
            "start": 1907,
            "end": 1935
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "tFooNumBadEnd",
            "optional": false,
            "typeAnnotation": null,
            "start": 1938,
            "end": 1951
          },
          "definite": false,
          "start": 1907,
          "end": 1951
        }
      ],
      "declare": false,
      "start": 1901,
      "end": 1952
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
            "name": "assign5",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "foo-",
                      "cooked": "foo-"
                    },
                    "tail": false,
                    "start": 1977,
                    "end": 1984
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "-end",
                      "cooked": "-end"
                    },
                    "tail": true,
                    "start": 1990,
                    "end": 1996
                  }
                ],
                "types": [
                  {
                    "type": "TSStringKeyword",
                    "start": 1984,
                    "end": 1990
                  }
                ],
                "start": 1977,
                "end": 1996
              },
              "start": 1975,
              "end": 1996
            },
            "start": 1968,
            "end": 1996
          },
          "init": {
            "type": "Identifier",
            "decorators": [],
            "name": "tFooNum",
            "optional": false,
            "typeAnnotation": null,
            "start": 1999,
            "end": 2006
          },
          "definite": false,
          "start": 1968,
          "end": 2006
        }
      ],
      "declare": false,
      "start": 1962,
      "end": 2007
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
            "name": "tA",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "a-",
                      "cooked": "a-"
                    },
                    "tail": false,
                    "start": 2111,
                    "end": 2116
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 2122,
                    "end": 2124
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 2116,
                    "end": 2122
                  }
                ],
                "start": 2111,
                "end": 2124
              },
              "start": 2109,
              "end": 2124
            },
            "start": 2107,
            "end": 2124
          },
          "init": null,
          "definite": false,
          "start": 2107,
          "end": 2124
        }
      ],
      "declare": true,
      "start": 2093,
      "end": 2125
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
            "name": "tAB",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "a-b-",
                      "cooked": "a-b-"
                    },
                    "tail": false,
                    "start": 2145,
                    "end": 2152
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 2158,
                    "end": 2160
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 2152,
                    "end": 2158
                  }
                ],
                "start": 2145,
                "end": 2160
              },
              "start": 2143,
              "end": 2160
            },
            "start": 2140,
            "end": 2160
          },
          "init": null,
          "definite": false,
          "start": 2140,
          "end": 2160
        }
      ],
      "declare": true,
      "start": 2126,
      "end": 2161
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
            "name": "tB",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "b-",
                      "cooked": "b-"
                    },
                    "tail": false,
                    "start": 2180,
                    "end": 2185
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 2191,
                    "end": 2193
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 2185,
                    "end": 2191
                  }
                ],
                "start": 2180,
                "end": 2193
              },
              "start": 2178,
              "end": 2193
            },
            "start": 2176,
            "end": 2193
          },
          "init": null,
          "definite": false,
          "start": 2176,
          "end": 2193
        }
      ],
      "declare": true,
      "start": 2162,
      "end": 2194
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
            "name": "tEndX",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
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
                    "start": 2216,
                    "end": 2219
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "-x",
                      "cooked": "-x"
                    },
                    "tail": true,
                    "start": 2225,
                    "end": 2229
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 2219,
                    "end": 2225
                  }
                ],
                "start": 2216,
                "end": 2229
              },
              "start": 2214,
              "end": 2229
            },
            "start": 2209,
            "end": 2229
          },
          "init": null,
          "definite": false,
          "start": 2209,
          "end": 2229
        }
      ],
      "declare": true,
      "start": 2195,
      "end": 2230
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
            "name": "tEndY",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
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
                    "start": 2252,
                    "end": 2255
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "-y",
                      "cooked": "-y"
                    },
                    "tail": true,
                    "start": 2261,
                    "end": 2265
                  }
                ],
                "types": [
                  {
                    "type": "TSNumberKeyword",
                    "start": 2255,
                    "end": 2261
                  }
                ],
                "start": 2252,
                "end": 2265
              },
              "start": 2250,
              "end": 2265
            },
            "start": 2245,
            "end": 2265
          },
          "init": null,
          "definite": false,
          "start": 2245,
          "end": 2265
        }
      ],
      "declare": true,
      "start": 2231,
      "end": 2266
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
            "name": "cmp1",
            "optional": false,
            "typeAnnotation": null,
            "start": 2274,
            "end": 2278
          },
          "init": {
            "type": "BinaryExpression",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "tA",
              "optional": false,
              "typeAnnotation": null,
              "start": 2281,
              "end": 2283
            },
            "operator": "===",
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "tAB",
              "optional": false,
              "typeAnnotation": null,
              "start": 2288,
              "end": 2291
            },
            "start": 2281,
            "end": 2291
          },
          "definite": false,
          "start": 2274,
          "end": 2291
        }
      ],
      "declare": false,
      "start": 2268,
      "end": 2292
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
            "name": "cmp2",
            "optional": false,
            "typeAnnotation": null,
            "start": 2340,
            "end": 2344
          },
          "init": {
            "type": "BinaryExpression",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "tA",
              "optional": false,
              "typeAnnotation": null,
              "start": 2347,
              "end": 2349
            },
            "operator": "===",
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "tB",
              "optional": false,
              "typeAnnotation": null,
              "start": 2354,
              "end": 2356
            },
            "start": 2347,
            "end": 2356
          },
          "definite": false,
          "start": 2340,
          "end": 2356
        }
      ],
      "declare": false,
      "start": 2334,
      "end": 2357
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
            "name": "cmp3",
            "optional": false,
            "typeAnnotation": null,
            "start": 2392,
            "end": 2396
          },
          "init": {
            "type": "BinaryExpression",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "tEndX",
              "optional": false,
              "typeAnnotation": null,
              "start": 2399,
              "end": 2404
            },
            "operator": "===",
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "tEndY",
              "optional": false,
              "typeAnnotation": null,
              "start": 2409,
              "end": 2414
            },
            "start": 2399,
            "end": 2414
          },
          "definite": false,
          "start": 2392,
          "end": 2414
        }
      ],
      "declare": false,
      "start": 2386,
      "end": 2415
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
            "name": "cmp4",
            "optional": false,
            "typeAnnotation": null,
            "start": 2450,
            "end": 2454
          },
          "init": {
            "type": "BinaryExpression",
            "left": {
              "type": "Identifier",
              "decorators": [],
              "name": "tA",
              "optional": false,
              "typeAnnotation": null,
              "start": 2457,
              "end": 2459
            },
            "operator": "===",
            "right": {
              "type": "Identifier",
              "decorators": [],
              "name": "tEndX",
              "optional": false,
              "typeAnnotation": null,
              "start": 2464,
              "end": 2469
            },
            "start": 2457,
            "end": 2469
          },
          "definite": false,
          "start": 2450,
          "end": 2469
        }
      ],
      "declare": false,
      "start": 2444,
      "end": 2470
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "switchTemplate",
        "optional": false,
        "typeAnnotation": null,
        "start": 2525,
        "end": 2539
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
              "type": "TSTemplateLiteralType",
              "quasis": [
                {
                  "type": "TemplateElement",
                  "value": {
                    "raw": "foo-",
                    "cooked": "foo-"
                  },
                  "tail": false,
                  "start": 2543,
                  "end": 2550
                },
                {
                  "type": "TemplateElement",
                  "value": {
                    "raw": "",
                    "cooked": ""
                  },
                  "tail": true,
                  "start": 2556,
                  "end": 2558
                }
              ],
              "types": [
                {
                  "type": "TSNumberKeyword",
                  "start": 2550,
                  "end": 2556
                }
              ],
              "start": 2543,
              "end": 2558
            },
            "start": 2541,
            "end": 2558
          },
          "start": 2540,
          "end": 2558
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "SwitchStatement",
            "discriminant": {
              "type": "Identifier",
              "decorators": [],
              "name": "x",
              "optional": false,
              "typeAnnotation": null,
              "start": 2574,
              "end": 2575
            },
            "cases": [
              {
                "type": "SwitchCase",
                "test": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "tFooNumEnd",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2592,
                  "end": 2602
                },
                "consequent": [
                  {
                    "type": "BreakStatement",
                    "label": null,
                    "start": 2616,
                    "end": 2622
                  }
                ],
                "start": 2587,
                "end": 2622
              },
              {
                "type": "SwitchCase",
                "test": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "tBarNum",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2636,
                  "end": 2643
                },
                "consequent": [
                  {
                    "type": "BreakStatement",
                    "label": null,
                    "start": 2666,
                    "end": 2672
                  }
                ],
                "start": 2631,
                "end": 2672
              }
            ],
            "start": 2566,
            "end": 2678
          }
        ],
        "start": 2560,
        "end": 2680
      },
      "expression": false,
      "start": 2516,
      "end": 2680
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "genericSource",
        "optional": false,
        "typeAnnotation": null,
        "start": 2753,
        "end": 2766
      },
      "generator": false,
      "async": false,
      "declare": false,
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
              "start": 2767,
              "end": 2768
            },
            "constraint": {
              "type": "TSTemplateLiteralType",
              "quasis": [
                {
                  "type": "TemplateElement",
                  "value": {
                    "raw": "foo-",
                    "cooked": "foo-"
                  },
                  "tail": false,
                  "start": 2777,
                  "end": 2784
                },
                {
                  "type": "TemplateElement",
                  "value": {
                    "raw": "",
                    "cooked": ""
                  },
                  "tail": true,
                  "start": 2790,
                  "end": 2792
                }
              ],
              "types": [
                {
                  "type": "TSStringKeyword",
                  "start": 2784,
                  "end": 2790
                }
              ],
              "start": 2777,
              "end": 2792
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 2767,
            "end": 2792
          }
        ],
        "start": 2766,
        "end": 2793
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
                "start": 2797,
                "end": 2798
              },
              "typeArguments": null,
              "start": 2797,
              "end": 2798
            },
            "start": 2795,
            "end": 2798
          },
          "start": 2794,
          "end": 2798
        }
      ],
      "returnType": null,
      "body": {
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
                  "name": "a",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSTemplateLiteralType",
                      "quasis": [
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "foo-",
                            "cooked": "foo-"
                          },
                          "tail": false,
                          "start": 2815,
                          "end": 2822
                        },
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "",
                            "cooked": ""
                          },
                          "tail": true,
                          "start": 2828,
                          "end": 2830
                        }
                      ],
                      "types": [
                        {
                          "type": "TSStringKeyword",
                          "start": 2822,
                          "end": 2828
                        }
                      ],
                      "start": 2815,
                      "end": 2830
                    },
                    "start": 2813,
                    "end": 2830
                  },
                  "start": 2812,
                  "end": 2830
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2833,
                  "end": 2834
                },
                "definite": false,
                "start": 2812,
                "end": 2834
              }
            ],
            "declare": false,
            "start": 2806,
            "end": 2835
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
                      "type": "TSTemplateLiteralType",
                      "quasis": [
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "bar-",
                            "cooked": "bar-"
                          },
                          "tail": false,
                          "start": 2849,
                          "end": 2856
                        },
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "",
                            "cooked": ""
                          },
                          "tail": true,
                          "start": 2862,
                          "end": 2864
                        }
                      ],
                      "types": [
                        {
                          "type": "TSStringKeyword",
                          "start": 2856,
                          "end": 2862
                        }
                      ],
                      "start": 2849,
                      "end": 2864
                    },
                    "start": 2847,
                    "end": 2864
                  },
                  "start": 2846,
                  "end": 2864
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2867,
                  "end": 2868
                },
                "definite": false,
                "start": 2846,
                "end": 2868
              }
            ],
            "declare": false,
            "start": 2840,
            "end": 2869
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
                      "type": "TSTemplateLiteralType",
                      "quasis": [
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "",
                            "cooked": ""
                          },
                          "tail": false,
                          "start": 2892,
                          "end": 2895
                        },
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "-end",
                            "cooked": "-end"
                          },
                          "tail": true,
                          "start": 2896,
                          "end": 2902
                        }
                      ],
                      "types": [
                        {
                          "type": "TSTypeReference",
                          "typeName": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "T",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 2895,
                            "end": 2896
                          },
                          "typeArguments": null,
                          "start": 2895,
                          "end": 2896
                        }
                      ],
                      "start": 2892,
                      "end": 2902
                    },
                    "start": 2890,
                    "end": 2902
                  },
                  "start": 2889,
                  "end": 2902
                },
                "init": {
                  "type": "TemplateLiteral",
                  "quasis": [
                    {
                      "type": "TemplateElement",
                      "value": {
                        "raw": "",
                        "cooked": ""
                      },
                      "tail": false,
                      "start": 2905,
                      "end": 2908
                    },
                    {
                      "type": "TemplateElement",
                      "value": {
                        "raw": "-end",
                        "cooked": "-end"
                      },
                      "tail": true,
                      "start": 2909,
                      "end": 2915
                    }
                  ],
                  "expressions": [
                    {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "x",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 2908,
                      "end": 2909
                    }
                  ],
                  "start": 2905,
                  "end": 2915
                },
                "definite": false,
                "start": 2889,
                "end": 2915
              }
            ],
            "declare": false,
            "start": 2883,
            "end": 2916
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
                      "type": "TSTemplateLiteralType",
                      "quasis": [
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "",
                            "cooked": ""
                          },
                          "tail": false,
                          "start": 2930,
                          "end": 2933
                        },
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "-end",
                            "cooked": "-end"
                          },
                          "tail": true,
                          "start": 2939,
                          "end": 2945
                        }
                      ],
                      "types": [
                        {
                          "type": "TSStringKeyword",
                          "start": 2933,
                          "end": 2939
                        }
                      ],
                      "start": 2930,
                      "end": 2945
                    },
                    "start": 2928,
                    "end": 2945
                  },
                  "start": 2927,
                  "end": 2945
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "c",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2948,
                  "end": 2949
                },
                "definite": false,
                "start": 2927,
                "end": 2949
              }
            ],
            "declare": false,
            "start": 2921,
            "end": 2950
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
                      "type": "TSTemplateLiteralType",
                      "quasis": [
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "bar-",
                            "cooked": "bar-"
                          },
                          "tail": false,
                          "start": 2964,
                          "end": 2971
                        },
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "-end",
                            "cooked": "-end"
                          },
                          "tail": true,
                          "start": 2977,
                          "end": 2983
                        }
                      ],
                      "types": [
                        {
                          "type": "TSStringKeyword",
                          "start": 2971,
                          "end": 2977
                        }
                      ],
                      "start": 2964,
                      "end": 2983
                    },
                    "start": 2962,
                    "end": 2983
                  },
                  "start": 2961,
                  "end": 2983
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "c",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 2986,
                  "end": 2987
                },
                "definite": false,
                "start": 2961,
                "end": 2987
              }
            ],
            "declare": false,
            "start": 2955,
            "end": 2988
          }
        ],
        "start": 2800,
        "end": 2999
      },
      "expression": false,
      "start": 2744,
      "end": 2999
    },
    {
      "type": "TSTypeAliasDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Wrap",
        "optional": false,
        "typeAnnotation": null,
        "start": 3006,
        "end": 3010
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
              "start": 3011,
              "end": 3012
            },
            "constraint": {
              "type": "TSUnionType",
              "types": [
                {
                  "type": "TSStringKeyword",
                  "start": 3021,
                  "end": 3027
                },
                {
                  "type": "TSNumberKeyword",
                  "start": 3030,
                  "end": 3036
                }
              ],
              "start": 3021,
              "end": 3036
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3011,
            "end": 3036
          }
        ],
        "start": 3010,
        "end": 3037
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
              "start": 3042,
              "end": 3043
            },
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTemplateLiteralType",
                "quasis": [
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "a-",
                      "cooked": "a-"
                    },
                    "tail": false,
                    "start": 3045,
                    "end": 3050
                  },
                  {
                    "type": "TemplateElement",
                    "value": {
                      "raw": "",
                      "cooked": ""
                    },
                    "tail": true,
                    "start": 3051,
                    "end": 3053
                  }
                ],
                "types": [
                  {
                    "type": "TSTypeReference",
                    "typeName": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "T",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 3050,
                      "end": 3051
                    },
                    "typeArguments": null,
                    "start": 3050,
                    "end": 3051
                  }
                ],
                "start": 3045,
                "end": 3053
              },
              "start": 3043,
              "end": 3053
            },
            "accessibility": null,
            "static": false,
            "start": 3042,
            "end": 3053
          }
        ],
        "start": 3040,
        "end": 3055
      },
      "declare": false,
      "start": 3001,
      "end": 3056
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
            "name": "wNum",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Wrap",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3075,
                  "end": 3079
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSNumberKeyword",
                      "start": 3080,
                      "end": 3086
                    }
                  ],
                  "start": 3079,
                  "end": 3087
                },
                "start": 3075,
                "end": 3087
              },
              "start": 3073,
              "end": 3087
            },
            "start": 3069,
            "end": 3087
          },
          "init": null,
          "definite": false,
          "start": 3069,
          "end": 3087
        }
      ],
      "declare": true,
      "start": 3057,
      "end": 3088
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
            "name": "wStr",
            "optional": false,
            "typeAnnotation": {
              "type": "TSTypeAnnotation",
              "typeAnnotation": {
                "type": "TSTypeReference",
                "typeName": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "Wrap",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3107,
                  "end": 3111
                },
                "typeArguments": {
                  "type": "TSTypeParameterInstantiation",
                  "params": [
                    {
                      "type": "TSStringKeyword",
                      "start": 3112,
                      "end": 3118
                    }
                  ],
                  "start": 3111,
                  "end": 3119
                },
                "start": 3107,
                "end": 3119
              },
              "start": 3105,
              "end": 3119
            },
            "start": 3101,
            "end": 3119
          },
          "init": null,
          "definite": false,
          "start": 3101,
          "end": 3119
        }
      ],
      "declare": true,
      "start": 3089,
      "end": 3120
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "AssignmentExpression",
        "operator": "=",
        "left": {
          "type": "Identifier",
          "decorators": [],
          "name": "wStr",
          "optional": false,
          "typeAnnotation": null,
          "start": 3121,
          "end": 3125
        },
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "wNum",
          "optional": false,
          "typeAnnotation": null,
          "start": 3128,
          "end": 3132
        },
        "start": 3121,
        "end": 3132
      },
      "directive": null,
      "start": 3121,
      "end": 3133
    },
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "genericVariance",
        "optional": false,
        "typeAnnotation": null,
        "start": 3144,
        "end": 3159
      },
      "generator": false,
      "async": false,
      "declare": false,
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
              "start": 3160,
              "end": 3161
            },
            "constraint": {
              "type": "TSStringKeyword",
              "start": 3170,
              "end": 3176
            },
            "default": null,
            "in": false,
            "out": false,
            "const": false,
            "start": 3160,
            "end": 3176
          }
        ],
        "start": 3159,
        "end": 3177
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
              "type": "TSTemplateLiteralType",
              "quasis": [
                {
                  "type": "TemplateElement",
                  "value": {
                    "raw": "",
                    "cooked": ""
                  },
                  "tail": false,
                  "start": 3181,
                  "end": 3184
                },
                {
                  "type": "TemplateElement",
                  "value": {
                    "raw": "-a",
                    "cooked": "-a"
                  },
                  "tail": true,
                  "start": 3185,
                  "end": 3189
                }
              ],
              "types": [
                {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3184,
                    "end": 3185
                  },
                  "typeArguments": null,
                  "start": 3184,
                  "end": 3185
                }
              ],
              "start": 3181,
              "end": 3189
            },
            "start": 3179,
            "end": 3189
          },
          "start": 3178,
          "end": 3189
        },
        {
          "type": "Identifier",
          "decorators": [],
          "name": "y",
          "optional": false,
          "typeAnnotation": {
            "type": "TSTypeAnnotation",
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
                  "start": 3194,
                  "end": 3197
                },
                {
                  "type": "TemplateElement",
                  "value": {
                    "raw": "-b",
                    "cooked": "-b"
                  },
                  "tail": true,
                  "start": 3198,
                  "end": 3202
                }
              ],
              "types": [
                {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "T",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3197,
                    "end": 3198
                  },
                  "typeArguments": null,
                  "start": 3197,
                  "end": 3198
                }
              ],
              "start": 3194,
              "end": 3202
            },
            "start": 3192,
            "end": 3202
          },
          "start": 3191,
          "end": 3202
        }
      ],
      "returnType": null,
      "body": {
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
                  "name": "ok",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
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
                          "start": 3220,
                          "end": 3223
                        },
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "-a",
                            "cooked": "-a"
                          },
                          "tail": true,
                          "start": 3229,
                          "end": 3233
                        }
                      ],
                      "types": [
                        {
                          "type": "TSStringKeyword",
                          "start": 3223,
                          "end": 3229
                        }
                      ],
                      "start": 3220,
                      "end": 3233
                    },
                    "start": 3218,
                    "end": 3233
                  },
                  "start": 3216,
                  "end": 3233
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3236,
                  "end": 3237
                },
                "definite": false,
                "start": 3216,
                "end": 3237
              }
            ],
            "declare": false,
            "start": 3210,
            "end": 3238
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
                      "type": "TSTemplateLiteralType",
                      "quasis": [
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "",
                            "cooked": ""
                          },
                          "tail": false,
                          "start": 3254,
                          "end": 3257
                        },
                        {
                          "type": "TemplateElement",
                          "value": {
                            "raw": "-b",
                            "cooked": "-b"
                          },
                          "tail": true,
                          "start": 3263,
                          "end": 3267
                        }
                      ],
                      "types": [
                        {
                          "type": "TSStringKeyword",
                          "start": 3257,
                          "end": 3263
                        }
                      ],
                      "start": 3254,
                      "end": 3267
                    },
                    "start": 3252,
                    "end": 3267
                  },
                  "start": 3249,
                  "end": 3267
                },
                "init": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "x",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3270,
                  "end": 3271
                },
                "definite": false,
                "start": 3249,
                "end": 3271
              }
            ],
            "declare": false,
            "start": 3243,
            "end": 3272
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
                  "name": "cmp",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 3292,
                  "end": 3295
                },
                "init": {
                  "type": "BinaryExpression",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "x",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3298,
                    "end": 3299
                  },
                  "operator": "===",
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "y",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 3304,
                    "end": 3305
                  },
                  "start": 3298,
                  "end": 3305
                },
                "definite": false,
                "start": 3292,
                "end": 3305
              }
            ],
            "declare": false,
            "start": 3286,
            "end": 3306
          }
        ],
        "start": 3204,
        "end": 3317
      },
      "expression": false,
      "start": 3135,
      "end": 3317
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 3317
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Identifier",
    "value": "type",
    "start": 36,
    "end": 40
  },
  {
    "type": "Identifier",
    "value": "PrefixSuffix",
    "start": 41,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 54,
    "end": 55
  },
  {
    "type": "Template",
    "value": "`pre-${",
    "start": 56,
    "end": 63
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 63,
    "end": 69
  },
  {
    "type": "Template",
    "value": "}-suf`",
    "start": 69,
    "end": 75
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 75,
    "end": 76
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 77,
    "end": 82
  },
  {
    "type": "Identifier",
    "value": "ps1",
    "start": 83,
    "end": 86
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 86,
    "end": 87
  },
  {
    "type": "Identifier",
    "value": "PrefixSuffix",
    "start": 88,
    "end": 100
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 101,
    "end": 102
  },
  {
    "type": "String",
    "value": "\"pre-ok-suf\"",
    "start": 103,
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
    "value": "const",
    "start": 117,
    "end": 122
  },
  {
    "type": "Identifier",
    "value": "ps2",
    "start": 123,
    "end": 126
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 126,
    "end": 127
  },
  {
    "type": "Identifier",
    "value": "PrefixSuffix",
    "start": 128,
    "end": 140
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 141,
    "end": 142
  },
  {
    "type": "String",
    "value": "\"pre--suf\"",
    "start": 143,
    "end": 153
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 153,
    "end": 154
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 155,
    "end": 160
  },
  {
    "type": "Identifier",
    "value": "ps3",
    "start": 161,
    "end": 164
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 164,
    "end": 165
  },
  {
    "type": "Identifier",
    "value": "PrefixSuffix",
    "start": 166,
    "end": 178
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 179,
    "end": 180
  },
  {
    "type": "String",
    "value": "\"bad-ok-suf\"",
    "start": 181,
    "end": 193
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 193,
    "end": 194
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 204,
    "end": 209
  },
  {
    "type": "Identifier",
    "value": "ps4",
    "start": 210,
    "end": 213
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 213,
    "end": 214
  },
  {
    "type": "Identifier",
    "value": "PrefixSuffix",
    "start": 215,
    "end": 227
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 228,
    "end": 229
  },
  {
    "type": "String",
    "value": "\"pre-ok-bad\"",
    "start": 230,
    "end": 242
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 242,
    "end": 243
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 286,
    "end": 290
  },
  {
    "type": "Identifier",
    "value": "OverlapEnds",
    "start": 291,
    "end": 302
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 303,
    "end": 304
  },
  {
    "type": "Template",
    "value": "`ab${",
    "start": 305,
    "end": 310
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 310,
    "end": 316
  },
  {
    "type": "Template",
    "value": "}ba`",
    "start": 316,
    "end": 320
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 320,
    "end": 321
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 322,
    "end": 327
  },
  {
    "type": "Identifier",
    "value": "oe1",
    "start": 328,
    "end": 331
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 331,
    "end": 332
  },
  {
    "type": "Identifier",
    "value": "OverlapEnds",
    "start": 333,
    "end": 344
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 345,
    "end": 346
  },
  {
    "type": "String",
    "value": "\"abba\"",
    "start": 347,
    "end": 353
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 353,
    "end": 354
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 355,
    "end": 360
  },
  {
    "type": "Identifier",
    "value": "oe2",
    "start": 361,
    "end": 364
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 364,
    "end": 365
  },
  {
    "type": "Identifier",
    "value": "OverlapEnds",
    "start": 366,
    "end": 377
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 378,
    "end": 379
  },
  {
    "type": "String",
    "value": "\"abxba\"",
    "start": 380,
    "end": 387
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 387,
    "end": 388
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 389,
    "end": 394
  },
  {
    "type": "Identifier",
    "value": "oe3",
    "start": 395,
    "end": 398
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 398,
    "end": 399
  },
  {
    "type": "Identifier",
    "value": "OverlapEnds",
    "start": 400,
    "end": 411
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 412,
    "end": 413
  },
  {
    "type": "String",
    "value": "\"aba\"",
    "start": 414,
    "end": 419
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 419,
    "end": 420
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 430,
    "end": 435
  },
  {
    "type": "Identifier",
    "value": "oe4",
    "start": 436,
    "end": 439
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 439,
    "end": 440
  },
  {
    "type": "Identifier",
    "value": "OverlapEnds",
    "start": 441,
    "end": 452
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 453,
    "end": 454
  },
  {
    "type": "String",
    "value": "\"ab\"",
    "start": 455,
    "end": 459
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 459,
    "end": 460
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 546,
    "end": 550
  },
  {
    "type": "Identifier",
    "value": "MultiMid",
    "start": 551,
    "end": 559
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 560,
    "end": 561
  },
  {
    "type": "Template",
    "value": "`a${",
    "start": 562,
    "end": 566
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 566,
    "end": 572
  },
  {
    "type": "Template",
    "value": "}b${",
    "start": 572,
    "end": 576
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 576,
    "end": 582
  },
  {
    "type": "Template",
    "value": "}c${",
    "start": 582,
    "end": 586
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 586,
    "end": 592
  },
  {
    "type": "Template",
    "value": "}d`",
    "start": 592,
    "end": 595
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 595,
    "end": 596
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 597,
    "end": 602
  },
  {
    "type": "Identifier",
    "value": "mm1",
    "start": 603,
    "end": 606
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 606,
    "end": 607
  },
  {
    "type": "Identifier",
    "value": "MultiMid",
    "start": 608,
    "end": 616
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 617,
    "end": 618
  },
  {
    "type": "String",
    "value": "\"abcd\"",
    "start": 619,
    "end": 625
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 625,
    "end": 626
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 627,
    "end": 632
  },
  {
    "type": "Identifier",
    "value": "mm2",
    "start": 633,
    "end": 636
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 636,
    "end": 637
  },
  {
    "type": "Identifier",
    "value": "MultiMid",
    "start": 638,
    "end": 646
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 647,
    "end": 648
  },
  {
    "type": "String",
    "value": "\"a1b2c3d\"",
    "start": 649,
    "end": 658
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 658,
    "end": 659
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 660,
    "end": 665
  },
  {
    "type": "Identifier",
    "value": "mm3",
    "start": 666,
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
    "value": "MultiMid",
    "start": 671,
    "end": 679
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 680,
    "end": 681
  },
  {
    "type": "String",
    "value": "\"acbd\"",
    "start": 682,
    "end": 688
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 688,
    "end": 689
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 713,
    "end": 718
  },
  {
    "type": "Identifier",
    "value": "mm4",
    "start": 719,
    "end": 722
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 722,
    "end": 723
  },
  {
    "type": "Identifier",
    "value": "MultiMid",
    "start": 724,
    "end": 732
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 733,
    "end": 734
  },
  {
    "type": "String",
    "value": "\"abd\"",
    "start": 735,
    "end": 740
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 740,
    "end": 741
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 772,
    "end": 777
  },
  {
    "type": "Identifier",
    "value": "mm5",
    "start": 778,
    "end": 781
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 781,
    "end": 782
  },
  {
    "type": "Identifier",
    "value": "MultiMid",
    "start": 783,
    "end": 791
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 792,
    "end": 793
  },
  {
    "type": "String",
    "value": "\"acd\"",
    "start": 794,
    "end": 799
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 799,
    "end": 800
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 832,
    "end": 836
  },
  {
    "type": "Identifier",
    "value": "OverlapMid",
    "start": 837,
    "end": 847
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 848,
    "end": 849
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 850,
    "end": 853
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 853,
    "end": 859
  },
  {
    "type": "Template",
    "value": "}ab${",
    "start": 859,
    "end": 864
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 864,
    "end": 870
  },
  {
    "type": "Template",
    "value": "}bc${",
    "start": 870,
    "end": 875
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 875,
    "end": 881
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 881,
    "end": 883
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 883,
    "end": 884
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 885,
    "end": 890
  },
  {
    "type": "Identifier",
    "value": "om1",
    "start": 891,
    "end": 894
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 894,
    "end": 895
  },
  {
    "type": "Identifier",
    "value": "OverlapMid",
    "start": 896,
    "end": 906
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 907,
    "end": 908
  },
  {
    "type": "String",
    "value": "\"abbc\"",
    "start": 909,
    "end": 915
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 915,
    "end": 916
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 917,
    "end": 922
  },
  {
    "type": "Identifier",
    "value": "om2",
    "start": 923,
    "end": 926
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 926,
    "end": 927
  },
  {
    "type": "Identifier",
    "value": "OverlapMid",
    "start": 928,
    "end": 938
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 939,
    "end": 940
  },
  {
    "type": "String",
    "value": "\"xab1bcy\"",
    "start": 941,
    "end": 950
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 950,
    "end": 951
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 952,
    "end": 957
  },
  {
    "type": "Identifier",
    "value": "om3",
    "start": 958,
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
    "value": "OverlapMid",
    "start": 963,
    "end": 973
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 974,
    "end": 975
  },
  {
    "type": "String",
    "value": "\"abc\"",
    "start": 976,
    "end": 981
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 981,
    "end": 982
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1036,
    "end": 1040
  },
  {
    "type": "Identifier",
    "value": "OrderMid",
    "start": 1041,
    "end": 1049
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1050,
    "end": 1051
  },
  {
    "type": "Template",
    "value": "`a${",
    "start": 1052,
    "end": 1056
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1056,
    "end": 1062
  },
  {
    "type": "Template",
    "value": "}b${",
    "start": 1062,
    "end": 1066
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1066,
    "end": 1072
  },
  {
    "type": "Template",
    "value": "}c`",
    "start": 1072,
    "end": 1075
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1075,
    "end": 1076
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1077,
    "end": 1082
  },
  {
    "type": "Identifier",
    "value": "ord1",
    "start": 1083,
    "end": 1087
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1087,
    "end": 1088
  },
  {
    "type": "Identifier",
    "value": "OrderMid",
    "start": 1089,
    "end": 1097
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1098,
    "end": 1099
  },
  {
    "type": "String",
    "value": "\"abc\"",
    "start": 1100,
    "end": 1105
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1105,
    "end": 1106
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1107,
    "end": 1112
  },
  {
    "type": "Identifier",
    "value": "ord2",
    "start": 1113,
    "end": 1117
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1117,
    "end": 1118
  },
  {
    "type": "Identifier",
    "value": "OrderMid",
    "start": 1119,
    "end": 1127
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1128,
    "end": 1129
  },
  {
    "type": "String",
    "value": "\"acb\"",
    "start": 1130,
    "end": 1135
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1135,
    "end": 1136
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1169,
    "end": 1173
  },
  {
    "type": "Identifier",
    "value": "EmptyMid",
    "start": 1174,
    "end": 1182
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1183,
    "end": 1184
  },
  {
    "type": "Template",
    "value": "`a${",
    "start": 1185,
    "end": 1189
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1189,
    "end": 1195
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1195,
    "end": 1198
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1198,
    "end": 1204
  },
  {
    "type": "Template",
    "value": "}b`",
    "start": 1204,
    "end": 1207
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1207,
    "end": 1208
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1209,
    "end": 1214
  },
  {
    "type": "Identifier",
    "value": "em1",
    "start": 1215,
    "end": 1218
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1218,
    "end": 1219
  },
  {
    "type": "Identifier",
    "value": "EmptyMid",
    "start": 1220,
    "end": 1228
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1229,
    "end": 1230
  },
  {
    "type": "String",
    "value": "\"axb\"",
    "start": 1231,
    "end": 1236
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1236,
    "end": 1237
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1238,
    "end": 1243
  },
  {
    "type": "Identifier",
    "value": "em2",
    "start": 1244,
    "end": 1247
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1247,
    "end": 1248
  },
  {
    "type": "Identifier",
    "value": "EmptyMid",
    "start": 1249,
    "end": 1257
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1258,
    "end": 1259
  },
  {
    "type": "String",
    "value": "\"ab\"",
    "start": 1260,
    "end": 1264
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1264,
    "end": 1265
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 1319,
    "end": 1323
  },
  {
    "type": "Identifier",
    "value": "EmptyAndNonEmptyMid",
    "start": 1324,
    "end": 1343
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1344,
    "end": 1345
  },
  {
    "type": "Template",
    "value": "`a${",
    "start": 1346,
    "end": 1350
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1350,
    "end": 1356
  },
  {
    "type": "Template",
    "value": "}${",
    "start": 1356,
    "end": 1359
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1359,
    "end": 1365
  },
  {
    "type": "Template",
    "value": "}x${",
    "start": 1365,
    "end": 1369
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1369,
    "end": 1375
  },
  {
    "type": "Template",
    "value": "}b`",
    "start": 1375,
    "end": 1378
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1378,
    "end": 1379
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1380,
    "end": 1385
  },
  {
    "type": "Identifier",
    "value": "enm1",
    "start": 1386,
    "end": 1390
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1390,
    "end": 1391
  },
  {
    "type": "Identifier",
    "value": "EmptyAndNonEmptyMid",
    "start": 1392,
    "end": 1411
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1412,
    "end": 1413
  },
  {
    "type": "String",
    "value": "\"a1xb\"",
    "start": 1414,
    "end": 1420
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1420,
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
    "value": "enm2",
    "start": 1428,
    "end": 1432
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1432,
    "end": 1433
  },
  {
    "type": "Identifier",
    "value": "EmptyAndNonEmptyMid",
    "start": 1434,
    "end": 1453
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1454,
    "end": 1455
  },
  {
    "type": "String",
    "value": "\"axb\"",
    "start": 1456,
    "end": 1461
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1461,
    "end": 1462
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1472,
    "end": 1477
  },
  {
    "type": "Identifier",
    "value": "enm3",
    "start": 1478,
    "end": 1482
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1482,
    "end": 1483
  },
  {
    "type": "Identifier",
    "value": "EmptyAndNonEmptyMid",
    "start": 1484,
    "end": 1503
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1504,
    "end": 1505
  },
  {
    "type": "String",
    "value": "\"a1b\"",
    "start": 1506,
    "end": 1511
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1511,
    "end": 1512
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1581,
    "end": 1588
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1589,
    "end": 1594
  },
  {
    "type": "Identifier",
    "value": "tFooNum",
    "start": 1595,
    "end": 1602
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1602,
    "end": 1603
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1604,
    "end": 1611
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1611,
    "end": 1617
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1617,
    "end": 1619
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1619,
    "end": 1620
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1621,
    "end": 1628
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1629,
    "end": 1634
  },
  {
    "type": "Identifier",
    "value": "tBarNum",
    "start": 1635,
    "end": 1642
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1642,
    "end": 1643
  },
  {
    "type": "Template",
    "value": "`bar-${",
    "start": 1644,
    "end": 1651
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1651,
    "end": 1657
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1657,
    "end": 1659
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1659,
    "end": 1660
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1661,
    "end": 1668
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1669,
    "end": 1674
  },
  {
    "type": "Identifier",
    "value": "tFooNumEnd",
    "start": 1675,
    "end": 1685
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1685,
    "end": 1686
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1687,
    "end": 1694
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1694,
    "end": 1700
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 1700,
    "end": 1706
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1706,
    "end": 1707
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 1708,
    "end": 1715
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1716,
    "end": 1721
  },
  {
    "type": "Identifier",
    "value": "tFooNumBadEnd",
    "start": 1722,
    "end": 1735
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1735,
    "end": 1736
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1737,
    "end": 1744
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 1744,
    "end": 1750
  },
  {
    "type": "Template",
    "value": "}-bad`",
    "start": 1750,
    "end": 1756
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1756,
    "end": 1757
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1759,
    "end": 1764
  },
  {
    "type": "Identifier",
    "value": "assign1",
    "start": 1765,
    "end": 1772
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1772,
    "end": 1773
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1774,
    "end": 1781
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1781,
    "end": 1787
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1787,
    "end": 1789
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1790,
    "end": 1791
  },
  {
    "type": "Identifier",
    "value": "tFooNum",
    "start": 1792,
    "end": 1799
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1799,
    "end": 1800
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1801,
    "end": 1806
  },
  {
    "type": "Identifier",
    "value": "assign2",
    "start": 1807,
    "end": 1814
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1814,
    "end": 1815
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1816,
    "end": 1823
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1823,
    "end": 1829
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 1829,
    "end": 1831
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1832,
    "end": 1833
  },
  {
    "type": "Identifier",
    "value": "tBarNum",
    "start": 1834,
    "end": 1841
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1841,
    "end": 1842
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1852,
    "end": 1857
  },
  {
    "type": "Identifier",
    "value": "assign3",
    "start": 1858,
    "end": 1865
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1865,
    "end": 1866
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1867,
    "end": 1874
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1874,
    "end": 1880
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 1880,
    "end": 1886
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1887,
    "end": 1888
  },
  {
    "type": "Identifier",
    "value": "tFooNumEnd",
    "start": 1889,
    "end": 1899
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1899,
    "end": 1900
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1901,
    "end": 1906
  },
  {
    "type": "Identifier",
    "value": "assign4",
    "start": 1907,
    "end": 1914
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1914,
    "end": 1915
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1916,
    "end": 1923
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1923,
    "end": 1929
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 1929,
    "end": 1935
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1936,
    "end": 1937
  },
  {
    "type": "Identifier",
    "value": "tFooNumBadEnd",
    "start": 1938,
    "end": 1951
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 1951,
    "end": 1952
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 1962,
    "end": 1967
  },
  {
    "type": "Identifier",
    "value": "assign5",
    "start": 1968,
    "end": 1975
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 1975,
    "end": 1976
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 1977,
    "end": 1984
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 1984,
    "end": 1990
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 1990,
    "end": 1996
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 1997,
    "end": 1998
  },
  {
    "type": "Identifier",
    "value": "tFooNum",
    "start": 1999,
    "end": 2006
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2006,
    "end": 2007
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2093,
    "end": 2100
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2101,
    "end": 2106
  },
  {
    "type": "Identifier",
    "value": "tA",
    "start": 2107,
    "end": 2109
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2109,
    "end": 2110
  },
  {
    "type": "Template",
    "value": "`a-${",
    "start": 2111,
    "end": 2116
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2116,
    "end": 2122
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 2122,
    "end": 2124
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2124,
    "end": 2125
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2126,
    "end": 2133
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2134,
    "end": 2139
  },
  {
    "type": "Identifier",
    "value": "tAB",
    "start": 2140,
    "end": 2143
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2143,
    "end": 2144
  },
  {
    "type": "Template",
    "value": "`a-b-${",
    "start": 2145,
    "end": 2152
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2152,
    "end": 2158
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 2158,
    "end": 2160
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2160,
    "end": 2161
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2162,
    "end": 2169
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2170,
    "end": 2175
  },
  {
    "type": "Identifier",
    "value": "tB",
    "start": 2176,
    "end": 2178
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2178,
    "end": 2179
  },
  {
    "type": "Template",
    "value": "`b-${",
    "start": 2180,
    "end": 2185
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2185,
    "end": 2191
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 2191,
    "end": 2193
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2193,
    "end": 2194
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2195,
    "end": 2202
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2203,
    "end": 2208
  },
  {
    "type": "Identifier",
    "value": "tEndX",
    "start": 2209,
    "end": 2214
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2214,
    "end": 2215
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 2216,
    "end": 2219
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2219,
    "end": 2225
  },
  {
    "type": "Template",
    "value": "}-x`",
    "start": 2225,
    "end": 2229
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2229,
    "end": 2230
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 2231,
    "end": 2238
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2239,
    "end": 2244
  },
  {
    "type": "Identifier",
    "value": "tEndY",
    "start": 2245,
    "end": 2250
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2250,
    "end": 2251
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 2252,
    "end": 2255
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2255,
    "end": 2261
  },
  {
    "type": "Template",
    "value": "}-y`",
    "start": 2261,
    "end": 2265
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2265,
    "end": 2266
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2268,
    "end": 2273
  },
  {
    "type": "Identifier",
    "value": "cmp1",
    "start": 2274,
    "end": 2278
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2279,
    "end": 2280
  },
  {
    "type": "Identifier",
    "value": "tA",
    "start": 2281,
    "end": 2283
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 2284,
    "end": 2287
  },
  {
    "type": "Identifier",
    "value": "tAB",
    "start": 2288,
    "end": 2291
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2291,
    "end": 2292
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2334,
    "end": 2339
  },
  {
    "type": "Identifier",
    "value": "cmp2",
    "start": 2340,
    "end": 2344
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2345,
    "end": 2346
  },
  {
    "type": "Identifier",
    "value": "tA",
    "start": 2347,
    "end": 2349
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 2350,
    "end": 2353
  },
  {
    "type": "Identifier",
    "value": "tB",
    "start": 2354,
    "end": 2356
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2356,
    "end": 2357
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2386,
    "end": 2391
  },
  {
    "type": "Identifier",
    "value": "cmp3",
    "start": 2392,
    "end": 2396
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2397,
    "end": 2398
  },
  {
    "type": "Identifier",
    "value": "tEndX",
    "start": 2399,
    "end": 2404
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 2405,
    "end": 2408
  },
  {
    "type": "Identifier",
    "value": "tEndY",
    "start": 2409,
    "end": 2414
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2414,
    "end": 2415
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2444,
    "end": 2449
  },
  {
    "type": "Identifier",
    "value": "cmp4",
    "start": 2450,
    "end": 2454
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2455,
    "end": 2456
  },
  {
    "type": "Identifier",
    "value": "tA",
    "start": 2457,
    "end": 2459
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 2460,
    "end": 2463
  },
  {
    "type": "Identifier",
    "value": "tEndX",
    "start": 2464,
    "end": 2469
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2469,
    "end": 2470
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2516,
    "end": 2524
  },
  {
    "type": "Identifier",
    "value": "switchTemplate",
    "start": 2525,
    "end": 2539
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2539,
    "end": 2540
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2540,
    "end": 2541
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2541,
    "end": 2542
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 2543,
    "end": 2550
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 2550,
    "end": 2556
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 2556,
    "end": 2558
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2558,
    "end": 2559
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2560,
    "end": 2561
  },
  {
    "type": "Keyword",
    "value": "switch",
    "start": 2566,
    "end": 2572
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2573,
    "end": 2574
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2574,
    "end": 2575
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2575,
    "end": 2576
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2577,
    "end": 2578
  },
  {
    "type": "Keyword",
    "value": "case",
    "start": 2587,
    "end": 2591
  },
  {
    "type": "Identifier",
    "value": "tFooNumEnd",
    "start": 2592,
    "end": 2602
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2602,
    "end": 2603
  },
  {
    "type": "Keyword",
    "value": "break",
    "start": 2616,
    "end": 2621
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2621,
    "end": 2622
  },
  {
    "type": "Keyword",
    "value": "case",
    "start": 2631,
    "end": 2635
  },
  {
    "type": "Identifier",
    "value": "tBarNum",
    "start": 2636,
    "end": 2643
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2643,
    "end": 2644
  },
  {
    "type": "Keyword",
    "value": "break",
    "start": 2666,
    "end": 2671
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2671,
    "end": 2672
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2677,
    "end": 2678
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2679,
    "end": 2680
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 2744,
    "end": 2752
  },
  {
    "type": "Identifier",
    "value": "genericSource",
    "start": 2753,
    "end": 2766
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 2766,
    "end": 2767
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2767,
    "end": 2768
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 2769,
    "end": 2776
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 2777,
    "end": 2784
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2784,
    "end": 2790
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 2790,
    "end": 2792
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 2792,
    "end": 2793
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 2793,
    "end": 2794
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2794,
    "end": 2795
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2795,
    "end": 2796
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2797,
    "end": 2798
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 2798,
    "end": 2799
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 2800,
    "end": 2801
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2806,
    "end": 2811
  },
  {
    "type": "Identifier",
    "value": "a",
    "start": 2812,
    "end": 2813
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2813,
    "end": 2814
  },
  {
    "type": "Template",
    "value": "`foo-${",
    "start": 2815,
    "end": 2822
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2822,
    "end": 2828
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 2828,
    "end": 2830
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2831,
    "end": 2832
  },
  {
    "type": "Identifier",
    "value": "x",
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
    "type": "Keyword",
    "value": "const",
    "start": 2840,
    "end": 2845
  },
  {
    "type": "Identifier",
    "value": "b",
    "start": 2846,
    "end": 2847
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2847,
    "end": 2848
  },
  {
    "type": "Template",
    "value": "`bar-${",
    "start": 2849,
    "end": 2856
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2856,
    "end": 2862
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 2862,
    "end": 2864
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2865,
    "end": 2866
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2867,
    "end": 2868
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2868,
    "end": 2869
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2883,
    "end": 2888
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2889,
    "end": 2890
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2890,
    "end": 2891
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 2892,
    "end": 2895
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 2895,
    "end": 2896
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 2896,
    "end": 2902
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2903,
    "end": 2904
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 2905,
    "end": 2908
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 2908,
    "end": 2909
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 2909,
    "end": 2915
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2915,
    "end": 2916
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2921,
    "end": 2926
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 2927,
    "end": 2928
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2928,
    "end": 2929
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 2930,
    "end": 2933
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2933,
    "end": 2939
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 2939,
    "end": 2945
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2946,
    "end": 2947
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2948,
    "end": 2949
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2949,
    "end": 2950
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 2955,
    "end": 2960
  },
  {
    "type": "Identifier",
    "value": "e",
    "start": 2961,
    "end": 2962
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 2962,
    "end": 2963
  },
  {
    "type": "Template",
    "value": "`bar-${",
    "start": 2964,
    "end": 2971
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 2971,
    "end": 2977
  },
  {
    "type": "Template",
    "value": "}-end`",
    "start": 2977,
    "end": 2983
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 2984,
    "end": 2985
  },
  {
    "type": "Identifier",
    "value": "c",
    "start": 2986,
    "end": 2987
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 2987,
    "end": 2988
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 2998,
    "end": 2999
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 3001,
    "end": 3005
  },
  {
    "type": "Identifier",
    "value": "Wrap",
    "start": 3006,
    "end": 3010
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3010,
    "end": 3011
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3011,
    "end": 3012
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3013,
    "end": 3020
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3021,
    "end": 3027
  },
  {
    "type": "Punctuator",
    "value": "|",
    "start": 3028,
    "end": 3029
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 3030,
    "end": 3036
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3036,
    "end": 3037
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3038,
    "end": 3039
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3040,
    "end": 3041
  },
  {
    "type": "Identifier",
    "value": "v",
    "start": 3042,
    "end": 3043
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3043,
    "end": 3044
  },
  {
    "type": "Template",
    "value": "`a-${",
    "start": 3045,
    "end": 3050
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3050,
    "end": 3051
  },
  {
    "type": "Template",
    "value": "}`",
    "start": 3051,
    "end": 3053
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3054,
    "end": 3055
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3055,
    "end": 3056
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3057,
    "end": 3064
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 3065,
    "end": 3068
  },
  {
    "type": "Identifier",
    "value": "wNum",
    "start": 3069,
    "end": 3073
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3073,
    "end": 3074
  },
  {
    "type": "Identifier",
    "value": "Wrap",
    "start": 3075,
    "end": 3079
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3079,
    "end": 3080
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 3080,
    "end": 3086
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3086,
    "end": 3087
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3087,
    "end": 3088
  },
  {
    "type": "Identifier",
    "value": "declare",
    "start": 3089,
    "end": 3096
  },
  {
    "type": "Keyword",
    "value": "let",
    "start": 3097,
    "end": 3100
  },
  {
    "type": "Identifier",
    "value": "wStr",
    "start": 3101,
    "end": 3105
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3105,
    "end": 3106
  },
  {
    "type": "Identifier",
    "value": "Wrap",
    "start": 3107,
    "end": 3111
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3111,
    "end": 3112
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3112,
    "end": 3118
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3118,
    "end": 3119
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3119,
    "end": 3120
  },
  {
    "type": "Identifier",
    "value": "wStr",
    "start": 3121,
    "end": 3125
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3126,
    "end": 3127
  },
  {
    "type": "Identifier",
    "value": "wNum",
    "start": 3128,
    "end": 3132
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3132,
    "end": 3133
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 3135,
    "end": 3143
  },
  {
    "type": "Identifier",
    "value": "genericVariance",
    "start": 3144,
    "end": 3159
  },
  {
    "type": "Punctuator",
    "value": "<",
    "start": 3159,
    "end": 3160
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3160,
    "end": 3161
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 3162,
    "end": 3169
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3170,
    "end": 3176
  },
  {
    "type": "Punctuator",
    "value": ">",
    "start": 3176,
    "end": 3177
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 3177,
    "end": 3178
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3178,
    "end": 3179
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3179,
    "end": 3180
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 3181,
    "end": 3184
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3184,
    "end": 3185
  },
  {
    "type": "Template",
    "value": "}-a`",
    "start": 3185,
    "end": 3189
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 3189,
    "end": 3190
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 3191,
    "end": 3192
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3192,
    "end": 3193
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 3194,
    "end": 3197
  },
  {
    "type": "Identifier",
    "value": "T",
    "start": 3197,
    "end": 3198
  },
  {
    "type": "Template",
    "value": "}-b`",
    "start": 3198,
    "end": 3202
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 3202,
    "end": 3203
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 3204,
    "end": 3205
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3210,
    "end": 3215
  },
  {
    "type": "Identifier",
    "value": "ok",
    "start": 3216,
    "end": 3218
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3218,
    "end": 3219
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 3220,
    "end": 3223
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3223,
    "end": 3229
  },
  {
    "type": "Template",
    "value": "}-a`",
    "start": 3229,
    "end": 3233
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3234,
    "end": 3235
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3236,
    "end": 3237
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3237,
    "end": 3238
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3243,
    "end": 3248
  },
  {
    "type": "Identifier",
    "value": "err",
    "start": 3249,
    "end": 3252
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 3252,
    "end": 3253
  },
  {
    "type": "Template",
    "value": "`${",
    "start": 3254,
    "end": 3257
  },
  {
    "type": "Identifier",
    "value": "string",
    "start": 3257,
    "end": 3263
  },
  {
    "type": "Template",
    "value": "}-b`",
    "start": 3263,
    "end": 3267
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3268,
    "end": 3269
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3270,
    "end": 3271
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3271,
    "end": 3272
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 3286,
    "end": 3291
  },
  {
    "type": "Identifier",
    "value": "cmp",
    "start": 3292,
    "end": 3295
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 3296,
    "end": 3297
  },
  {
    "type": "Identifier",
    "value": "x",
    "start": 3298,
    "end": 3299
  },
  {
    "type": "Punctuator",
    "value": "===",
    "start": 3300,
    "end": 3303
  },
  {
    "type": "Identifier",
    "value": "y",
    "start": 3304,
    "end": 3305
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 3305,
    "end": 3306
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 3316,
    "end": 3317
  }
]
```
