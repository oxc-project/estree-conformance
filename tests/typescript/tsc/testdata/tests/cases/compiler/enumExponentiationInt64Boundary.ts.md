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
        "name": "Pow",
        "optional": false,
        "typeAnnotation": null,
        "start": 5,
        "end": 8
      },
      "body": {
        "type": "TSEnumBody",
        "members": [
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TwoTo63Pow1",
              "optional": false,
              "typeAnnotation": null,
              "start": 15,
              "end": 26
            },
            "initializer": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "Literal",
                  "value": 2,
                  "raw": "2",
                  "start": 30,
                  "end": 31
                },
                "operator": "**",
                "right": {
                  "type": "Literal",
                  "value": 63,
                  "raw": "63",
                  "start": 35,
                  "end": 37
                },
                "start": 30,
                "end": 37
              },
              "operator": "**",
              "right": {
                "type": "Literal",
                "value": 1,
                "raw": "1",
                "start": 42,
                "end": 43
              },
              "start": 29,
              "end": 43
            },
            "computed": false,
            "start": 15,
            "end": 43
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TwoTo63Pow2",
              "optional": false,
              "typeAnnotation": null,
              "start": 49,
              "end": 60
            },
            "initializer": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "Literal",
                  "value": 2,
                  "raw": "2",
                  "start": 64,
                  "end": 65
                },
                "operator": "**",
                "right": {
                  "type": "Literal",
                  "value": 63,
                  "raw": "63",
                  "start": 69,
                  "end": 71
                },
                "start": 64,
                "end": 71
              },
              "operator": "**",
              "right": {
                "type": "Literal",
                "value": 2,
                "raw": "2",
                "start": 76,
                "end": 77
              },
              "start": 63,
              "end": 77
            },
            "computed": false,
            "start": 49,
            "end": 77
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "TwoTo63Pow3",
              "optional": false,
              "typeAnnotation": null,
              "start": 83,
              "end": 94
            },
            "initializer": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "Literal",
                  "value": 2,
                  "raw": "2",
                  "start": 98,
                  "end": 99
                },
                "operator": "**",
                "right": {
                  "type": "Literal",
                  "value": 63,
                  "raw": "63",
                  "start": 103,
                  "end": 105
                },
                "start": 98,
                "end": 105
              },
              "operator": "**",
              "right": {
                "type": "Literal",
                "value": 3,
                "raw": "3",
                "start": 110,
                "end": 111
              },
              "start": 97,
              "end": 111
            },
            "computed": false,
            "start": 83,
            "end": 111
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "NegativeTwoTo63Pow3",
              "optional": false,
              "typeAnnotation": null,
              "start": 117,
              "end": 136
            },
            "initializer": {
              "type": "BinaryExpression",
              "left": {
                "type": "UnaryExpression",
                "operator": "-",
                "argument": {
                  "type": "BinaryExpression",
                  "left": {
                    "type": "Literal",
                    "value": 2,
                    "raw": "2",
                    "start": 142,
                    "end": 143
                  },
                  "operator": "**",
                  "right": {
                    "type": "Literal",
                    "value": 63,
                    "raw": "63",
                    "start": 147,
                    "end": 149
                  },
                  "start": 142,
                  "end": 149
                },
                "prefix": true,
                "start": 140,
                "end": 150
              },
              "operator": "**",
              "right": {
                "type": "Literal",
                "value": 3,
                "raw": "3",
                "start": 155,
                "end": 156
              },
              "start": 139,
              "end": 156
            },
            "computed": false,
            "start": 117,
            "end": 156
          },
          {
            "type": "TSEnumMember",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "BelowTwoTo63",
              "optional": false,
              "typeAnnotation": null,
              "start": 162,
              "end": 174
            },
            "initializer": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "BinaryExpression",
                  "left": {
                    "type": "Literal",
                    "value": 2,
                    "raw": "2",
                    "start": 178,
                    "end": 179
                  },
                  "operator": "**",
                  "right": {
                    "type": "Literal",
                    "value": 63,
                    "raw": "63",
                    "start": 183,
                    "end": 185
                  },
                  "start": 178,
                  "end": 185
                },
                "operator": "-",
                "right": {
                  "type": "Literal",
                  "value": 1024,
                  "raw": "1024",
                  "start": 188,
                  "end": 192
                },
                "start": 178,
                "end": 192
              },
              "operator": "**",
              "right": {
                "type": "Literal",
                "value": 1,
                "raw": "1",
                "start": 197,
                "end": 198
              },
              "start": 177,
              "end": 198
            },
            "computed": false,
            "start": 162,
            "end": 198
          }
        ],
        "start": 9,
        "end": 201
      },
      "const": false,
      "declare": false,
      "start": 0,
      "end": 201
    }
  ],
  "sourceType": "script",
  "hashbang": null,
  "start": 0,
  "end": 201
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
    "value": "Pow",
    "start": 5,
    "end": 8
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 9,
    "end": 10
  },
  {
    "type": "Identifier",
    "value": "TwoTo63Pow1",
    "start": 15,
    "end": 26
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 27,
    "end": 28
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 29,
    "end": 30
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 30,
    "end": 31
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 32,
    "end": 34
  },
  {
    "type": "Numeric",
    "value": "63",
    "start": 35,
    "end": 37
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 37,
    "end": 38
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 39,
    "end": 41
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 42,
    "end": 43
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 43,
    "end": 44
  },
  {
    "type": "Identifier",
    "value": "TwoTo63Pow2",
    "start": 49,
    "end": 60
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 61,
    "end": 62
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 63,
    "end": 64
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 64,
    "end": 65
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 66,
    "end": 68
  },
  {
    "type": "Numeric",
    "value": "63",
    "start": 69,
    "end": 71
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 71,
    "end": 72
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 73,
    "end": 75
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 76,
    "end": 77
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 77,
    "end": 78
  },
  {
    "type": "Identifier",
    "value": "TwoTo63Pow3",
    "start": 83,
    "end": 94
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 95,
    "end": 96
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 97,
    "end": 98
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 98,
    "end": 99
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 100,
    "end": 102
  },
  {
    "type": "Numeric",
    "value": "63",
    "start": 103,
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
    "value": "**",
    "start": 107,
    "end": 109
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 110,
    "end": 111
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 111,
    "end": 112
  },
  {
    "type": "Identifier",
    "value": "NegativeTwoTo63Pow3",
    "start": 117,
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
    "value": "(",
    "start": 139,
    "end": 140
  },
  {
    "type": "Punctuator",
    "value": "-",
    "start": 140,
    "end": 141
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 141,
    "end": 142
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 142,
    "end": 143
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 144,
    "end": 146
  },
  {
    "type": "Numeric",
    "value": "63",
    "start": 147,
    "end": 149
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 149,
    "end": 150
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 150,
    "end": 151
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 152,
    "end": 154
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 155,
    "end": 156
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 156,
    "end": 157
  },
  {
    "type": "Identifier",
    "value": "BelowTwoTo63",
    "start": 162,
    "end": 174
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 175,
    "end": 176
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 177,
    "end": 178
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 178,
    "end": 179
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 180,
    "end": 182
  },
  {
    "type": "Numeric",
    "value": "63",
    "start": 183,
    "end": 185
  },
  {
    "type": "Punctuator",
    "value": "-",
    "start": 186,
    "end": 187
  },
  {
    "type": "Numeric",
    "value": "1024",
    "start": 188,
    "end": 192
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 192,
    "end": 193
  },
  {
    "type": "Punctuator",
    "value": "**",
    "start": 194,
    "end": 196
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 197,
    "end": 198
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 198,
    "end": 199
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 200,
    "end": 201
  }
]
```
