__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportDefaultDeclaration",
      "declaration": {
        "type": "ClassDeclaration",
        "decorators": [],
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "Holidays",
          "optional": false,
          "typeAnnotation": null,
          "start": 21,
          "end": 29
        },
        "typeParameters": null,
        "superClass": null,
        "superTypeArguments": null,
        "implements": [],
        "body": {
          "type": "ClassBody",
          "body": [
            {
              "type": "MethodDefinition",
              "decorators": [],
              "key": {
                "type": "Identifier",
                "decorators": [],
                "name": "constructor",
                "optional": false,
                "typeAnnotation": null,
                "start": 34,
                "end": 45
              },
              "value": {
                "type": "FunctionExpression",
                "id": null,
                "generator": false,
                "async": false,
                "declare": false,
                "typeParameters": null,
                "params": [
                  {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "country",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 46,
                    "end": 53
                  }
                ],
                "returnType": null,
                "body": {
                  "type": "BlockStatement",
                  "body": [
                    {
                      "type": "ExpressionStatement",
                      "expression": {
                        "type": "AssignmentExpression",
                        "operator": "=",
                        "left": {
                          "type": "MemberExpression",
                          "object": {
                            "type": "ThisExpression",
                            "start": 61,
                            "end": 65
                          },
                          "property": {
                            "type": "Identifier",
                            "decorators": [],
                            "name": "country",
                            "optional": false,
                            "typeAnnotation": null,
                            "start": 66,
                            "end": 73
                          },
                          "optional": false,
                          "computed": false,
                          "start": 61,
                          "end": 73
                        },
                        "right": {
                          "type": "CallExpression",
                          "callee": {
                            "type": "MemberExpression",
                            "object": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "Holidays",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 76,
                              "end": 84
                            },
                            "property": {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "normalize",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 85,
                              "end": 94
                            },
                            "optional": false,
                            "computed": false,
                            "start": 76,
                            "end": 94
                          },
                          "typeArguments": null,
                          "arguments": [
                            {
                              "type": "Identifier",
                              "decorators": [],
                              "name": "country",
                              "optional": false,
                              "typeAnnotation": null,
                              "start": 95,
                              "end": 102
                            }
                          ],
                          "optional": false,
                          "start": 76,
                          "end": 103
                        },
                        "start": 61,
                        "end": 103
                      },
                      "directive": null,
                      "start": 61,
                      "end": 103
                    }
                  ],
                  "start": 55,
                  "end": 107
                },
                "expression": false,
                "start": 45,
                "end": 107
              },
              "kind": "constructor",
              "computed": false,
              "static": false,
              "override": false,
              "optional": false,
              "accessibility": null,
              "start": 34,
              "end": 107
            }
          ],
          "start": 30,
          "end": 109
        },
        "abstract": false,
        "declare": false,
        "start": 15,
        "end": 109
      },
      "exportKind": "value",
      "start": 0,
      "end": 109
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "AssignmentExpression",
        "operator": "=",
        "left": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Holidays",
            "optional": false,
            "typeAnnotation": null,
            "start": 111,
            "end": 119
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "normalize",
            "optional": false,
            "typeAnnotation": null,
            "start": 120,
            "end": 129
          },
          "optional": false,
          "computed": false,
          "start": 111,
          "end": 129
        },
        "right": {
          "type": "FunctionExpression",
          "id": null,
          "generator": false,
          "async": false,
          "declare": false,
          "typeParameters": null,
          "params": [
            {
              "type": "Identifier",
              "decorators": [],
              "name": "country",
              "optional": false,
              "typeAnnotation": null,
              "start": 142,
              "end": 149
            }
          ],
          "returnType": null,
          "body": {
            "type": "BlockStatement",
            "body": [
              {
                "type": "ReturnStatement",
                "argument": {
                  "type": "CallExpression",
                  "callee": {
                    "type": "MemberExpression",
                    "object": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "country",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 162,
                      "end": 169
                    },
                    "property": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "toUpperCase",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 170,
                      "end": 181
                    },
                    "optional": false,
                    "computed": false,
                    "start": 162,
                    "end": 181
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "optional": false,
                  "start": 162,
                  "end": 183
                },
                "start": 155,
                "end": 183
              }
            ],
            "start": 151,
            "end": 185
          },
          "expression": false,
          "start": 132,
          "end": 185
        },
        "start": 111,
        "end": 185
      },
      "directive": null,
      "start": 111,
      "end": 185
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 186
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "export",
    "start": 0,
    "end": 6
  },
  {
    "type": "Keyword",
    "value": "default",
    "start": 7,
    "end": 14
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 15,
    "end": 20
  },
  {
    "type": "Identifier",
    "value": "Holidays",
    "start": 21,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 30,
    "end": 31
  },
  {
    "type": "Identifier",
    "value": "constructor",
    "start": 34,
    "end": 45
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 45,
    "end": 46
  },
  {
    "type": "Identifier",
    "value": "country",
    "start": 46,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 53,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 55,
    "end": 56
  },
  {
    "type": "Keyword",
    "value": "this",
    "start": 61,
    "end": 65
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 65,
    "end": 66
  },
  {
    "type": "Identifier",
    "value": "country",
    "start": 66,
    "end": 73
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 74,
    "end": 75
  },
  {
    "type": "Identifier",
    "value": "Holidays",
    "start": 76,
    "end": 84
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 84,
    "end": 85
  },
  {
    "type": "Identifier",
    "value": "normalize",
    "start": 85,
    "end": 94
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 94,
    "end": 95
  },
  {
    "type": "Identifier",
    "value": "country",
    "start": 95,
    "end": 102
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 102,
    "end": 103
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 106,
    "end": 107
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 108,
    "end": 109
  },
  {
    "type": "Identifier",
    "value": "Holidays",
    "start": 111,
    "end": 119
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 119,
    "end": 120
  },
  {
    "type": "Identifier",
    "value": "normalize",
    "start": 120,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 130,
    "end": 131
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 132,
    "end": 140
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 141,
    "end": 142
  },
  {
    "type": "Identifier",
    "value": "country",
    "start": 142,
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
    "value": "{",
    "start": 151,
    "end": 152
  },
  {
    "type": "Keyword",
    "value": "return",
    "start": 155,
    "end": 161
  },
  {
    "type": "Identifier",
    "value": "country",
    "start": 162,
    "end": 169
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 169,
    "end": 170
  },
  {
    "type": "Identifier",
    "value": "toUpperCase",
    "start": 170,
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
    "value": "}",
    "start": 184,
    "end": 185
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "helper",
        "optional": false,
        "typeAnnotation": null,
        "start": 9,
        "end": 15
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [],
        "start": 18,
        "end": 20
      },
      "expression": false,
      "start": 0,
      "end": 20
    },
    {
      "type": "ExportDefaultDeclaration",
      "declaration": {
        "type": "ClassDeclaration",
        "decorators": [],
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "Aliased",
          "optional": false,
          "typeAnnotation": null,
          "start": 43,
          "end": 50
        },
        "typeParameters": null,
        "superClass": null,
        "superTypeArguments": null,
        "implements": [],
        "body": {
          "type": "ClassBody",
          "body": [],
          "start": 51,
          "end": 53
        },
        "abstract": false,
        "declare": false,
        "start": 37,
        "end": 53
      },
      "exportKind": "value",
      "start": 22,
      "end": 53
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "AssignmentExpression",
        "operator": "=",
        "left": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Aliased",
            "optional": false,
            "typeAnnotation": null,
            "start": 55,
            "end": 62
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "helper",
            "optional": false,
            "typeAnnotation": null,
            "start": 63,
            "end": 69
          },
          "optional": false,
          "computed": false,
          "start": 55,
          "end": 69
        },
        "right": {
          "type": "Identifier",
          "decorators": [],
          "name": "helper",
          "optional": false,
          "typeAnnotation": null,
          "start": 72,
          "end": 78
        },
        "start": 55,
        "end": 78
      },
      "directive": null,
      "start": 55,
      "end": 78
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 79
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "function",
    "start": 0,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "helper",
    "start": 9,
    "end": 15
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 15,
    "end": 16
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 16,
    "end": 17
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 18,
    "end": 19
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 19,
    "end": 20
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 22,
    "end": 28
  },
  {
    "type": "Keyword",
    "value": "default",
    "start": 29,
    "end": 36
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 37,
    "end": 42
  },
  {
    "type": "Identifier",
    "value": "Aliased",
    "start": 43,
    "end": 50
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 51,
    "end": 52
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 52,
    "end": 53
  },
  {
    "type": "Identifier",
    "value": "Aliased",
    "start": 55,
    "end": 62
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 62,
    "end": 63
  },
  {
    "type": "Identifier",
    "value": "helper",
    "start": 63,
    "end": 69
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 70,
    "end": 71
  },
  {
    "type": "Identifier",
    "value": "helper",
    "start": 72,
    "end": 78
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "FunctionDeclaration",
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "mixin",
        "optional": false,
        "typeAnnotation": null,
        "start": 9,
        "end": 14
      },
      "generator": false,
      "async": false,
      "declare": false,
      "typeParameters": null,
      "params": [
        {
          "type": "Identifier",
          "decorators": [],
          "name": "Base",
          "optional": false,
          "typeAnnotation": null,
          "start": 15,
          "end": 19
        }
      ],
      "returnType": null,
      "body": {
        "type": "BlockStatement",
        "body": [
          {
            "type": "ReturnStatement",
            "argument": {
              "type": "ClassExpression",
              "decorators": [],
              "id": null,
              "typeParameters": null,
              "superClass": {
                "type": "Identifier",
                "decorators": [],
                "name": "Base",
                "optional": false,
                "typeAnnotation": null,
                "start": 46,
                "end": 50
              },
              "superTypeArguments": null,
              "implements": [],
              "body": {
                "type": "ClassBody",
                "body": [],
                "start": 51,
                "end": 53
              },
              "abstract": false,
              "declare": false,
              "start": 32,
              "end": 53
            },
            "start": 25,
            "end": 53
          }
        ],
        "start": 21,
        "end": 55
      },
      "expression": false,
      "start": 0,
      "end": 55
    },
    {
      "type": "ClassDeclaration",
      "decorators": [],
      "id": {
        "type": "Identifier",
        "decorators": [],
        "name": "Root",
        "optional": false,
        "typeAnnotation": null,
        "start": 63,
        "end": 67
      },
      "typeParameters": null,
      "superClass": null,
      "superTypeArguments": null,
      "implements": [],
      "body": {
        "type": "ClassBody",
        "body": [],
        "start": 68,
        "end": 70
      },
      "abstract": false,
      "declare": false,
      "start": 57,
      "end": 70
    },
    {
      "type": "ExportDefaultDeclaration",
      "declaration": {
        "type": "ClassDeclaration",
        "decorators": [],
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "Derived",
          "optional": false,
          "typeAnnotation": null,
          "start": 93,
          "end": 100
        },
        "typeParameters": null,
        "superClass": {
          "type": "CallExpression",
          "callee": {
            "type": "Identifier",
            "decorators": [],
            "name": "mixin",
            "optional": false,
            "typeAnnotation": null,
            "start": 109,
            "end": 114
          },
          "typeArguments": null,
          "arguments": [
            {
              "type": "Identifier",
              "decorators": [],
              "name": "Root",
              "optional": false,
              "typeAnnotation": null,
              "start": 115,
              "end": 119
            }
          ],
          "optional": false,
          "start": 109,
          "end": 120
        },
        "superTypeArguments": null,
        "implements": [],
        "body": {
          "type": "ClassBody",
          "body": [],
          "start": 121,
          "end": 123
        },
        "abstract": false,
        "declare": false,
        "start": 87,
        "end": 123
      },
      "exportKind": "value",
      "start": 72,
      "end": 123
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "AssignmentExpression",
        "operator": "=",
        "left": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Derived",
            "optional": false,
            "typeAnnotation": null,
            "start": 125,
            "end": 132
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "version",
            "optional": false,
            "typeAnnotation": null,
            "start": 133,
            "end": 140
          },
          "optional": false,
          "computed": false,
          "start": 125,
          "end": 140
        },
        "right": {
          "type": "Literal",
          "value": 1,
          "raw": "1",
          "start": 143,
          "end": 144
        },
        "start": 125,
        "end": 144
      },
      "directive": null,
      "start": 125,
      "end": 144
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 145
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "function",
    "start": 0,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "mixin",
    "start": 9,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "Base",
    "start": 15,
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
    "value": "{",
    "start": 21,
    "end": 22
  },
  {
    "type": "Keyword",
    "value": "return",
    "start": 25,
    "end": 31
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 32,
    "end": 37
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 38,
    "end": 45
  },
  {
    "type": "Identifier",
    "value": "Base",
    "start": 46,
    "end": 50
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 51,
    "end": 52
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 52,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 54,
    "end": 55
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 57,
    "end": 62
  },
  {
    "type": "Identifier",
    "value": "Root",
    "start": 63,
    "end": 67
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 68,
    "end": 69
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 69,
    "end": 70
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 72,
    "end": 78
  },
  {
    "type": "Keyword",
    "value": "default",
    "start": 79,
    "end": 86
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 87,
    "end": 92
  },
  {
    "type": "Identifier",
    "value": "Derived",
    "start": 93,
    "end": 100
  },
  {
    "type": "Keyword",
    "value": "extends",
    "start": 101,
    "end": 108
  },
  {
    "type": "Identifier",
    "value": "mixin",
    "start": 109,
    "end": 114
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 114,
    "end": 115
  },
  {
    "type": "Identifier",
    "value": "Root",
    "start": 115,
    "end": 119
  },
  {
    "type": "Punctuator",
    "value": ")",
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
    "value": "}",
    "start": 122,
    "end": 123
  },
  {
    "type": "Identifier",
    "value": "Derived",
    "start": 125,
    "end": 132
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 132,
    "end": 133
  },
  {
    "type": "Identifier",
    "value": "version",
    "start": 133,
    "end": 140
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 141,
    "end": 142
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 143,
    "end": 144
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportDefaultSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Holidays",
            "optional": false,
            "typeAnnotation": null,
            "start": 7,
            "end": 15
          },
          "start": 7,
          "end": 15
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./holidays.js",
        "raw": "\"./holidays.js\"",
        "start": 21,
        "end": 36
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 0,
      "end": 36
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportDefaultSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Aliased",
            "optional": false,
            "typeAnnotation": null,
            "start": 44,
            "end": 51
          },
          "start": 44,
          "end": 51
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./alias.js",
        "raw": "\"./alias.js\"",
        "start": 57,
        "end": 69
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 37,
      "end": 69
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportDefaultSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Derived",
            "optional": false,
            "typeAnnotation": null,
            "start": 77,
            "end": 84
          },
          "start": 77,
          "end": 84
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./base.js",
        "raw": "\"./base.js\"",
        "start": 90,
        "end": 101
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 70,
      "end": 101
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Holidays",
            "optional": false,
            "typeAnnotation": null,
            "start": 103,
            "end": 111
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "normalize",
            "optional": false,
            "typeAnnotation": null,
            "start": 112,
            "end": 121
          },
          "optional": false,
          "computed": false,
          "start": 103,
          "end": 121
        },
        "typeArguments": null,
        "arguments": [
          {
            "type": "Literal",
            "value": "us",
            "raw": "\"us\"",
            "start": 122,
            "end": 126
          }
        ],
        "optional": false,
        "start": 103,
        "end": 127
      },
      "directive": null,
      "start": 103,
      "end": 127
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "CallExpression",
        "callee": {
          "type": "MemberExpression",
          "object": {
            "type": "Identifier",
            "decorators": [],
            "name": "Aliased",
            "optional": false,
            "typeAnnotation": null,
            "start": 128,
            "end": 135
          },
          "property": {
            "type": "Identifier",
            "decorators": [],
            "name": "helper",
            "optional": false,
            "typeAnnotation": null,
            "start": 136,
            "end": 142
          },
          "optional": false,
          "computed": false,
          "start": 128,
          "end": 142
        },
        "typeArguments": null,
        "arguments": [],
        "optional": false,
        "start": 128,
        "end": 144
      },
      "directive": null,
      "start": 128,
      "end": 144
    },
    {
      "type": "ExpressionStatement",
      "expression": {
        "type": "MemberExpression",
        "object": {
          "type": "Identifier",
          "decorators": [],
          "name": "Derived",
          "optional": false,
          "typeAnnotation": null,
          "start": 145,
          "end": 152
        },
        "property": {
          "type": "Identifier",
          "decorators": [],
          "name": "version",
          "optional": false,
          "typeAnnotation": null,
          "start": 153,
          "end": 160
        },
        "optional": false,
        "computed": false,
        "start": 145,
        "end": 160
      },
      "directive": null,
      "start": 145,
      "end": 160
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 160
}
```
__ESTREE_TEST__:TOKENS:
```json
[
  {
    "type": "Keyword",
    "value": "import",
    "start": 0,
    "end": 6
  },
  {
    "type": "Identifier",
    "value": "Holidays",
    "start": 7,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 16,
    "end": 20
  },
  {
    "type": "String",
    "value": "\"./holidays.js\"",
    "start": 21,
    "end": 36
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 37,
    "end": 43
  },
  {
    "type": "Identifier",
    "value": "Aliased",
    "start": 44,
    "end": 51
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 52,
    "end": 56
  },
  {
    "type": "String",
    "value": "\"./alias.js\"",
    "start": 57,
    "end": 69
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 70,
    "end": 76
  },
  {
    "type": "Identifier",
    "value": "Derived",
    "start": 77,
    "end": 84
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 85,
    "end": 89
  },
  {
    "type": "String",
    "value": "\"./base.js\"",
    "start": 90,
    "end": 101
  },
  {
    "type": "Identifier",
    "value": "Holidays",
    "start": 103,
    "end": 111
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 111,
    "end": 112
  },
  {
    "type": "Identifier",
    "value": "normalize",
    "start": 112,
    "end": 121
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 121,
    "end": 122
  },
  {
    "type": "String",
    "value": "\"us\"",
    "start": 122,
    "end": 126
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 126,
    "end": 127
  },
  {
    "type": "Identifier",
    "value": "Aliased",
    "start": 128,
    "end": 135
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 135,
    "end": 136
  },
  {
    "type": "Identifier",
    "value": "helper",
    "start": 136,
    "end": 142
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 142,
    "end": 143
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 143,
    "end": 144
  },
  {
    "type": "Identifier",
    "value": "Derived",
    "start": 145,
    "end": 152
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 152,
    "end": 153
  },
  {
    "type": "Identifier",
    "value": "version",
    "start": 153,
    "end": 160
  }
]
```
