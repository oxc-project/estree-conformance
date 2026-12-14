__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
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
              "name": "alpha",
              "optional": false,
              "typeAnnotation": null,
              "start": 13,
              "end": 18
            },
            "init": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 21,
              "end": 22
            },
            "definite": false,
            "start": 13,
            "end": 22
          }
        ],
        "declare": false,
        "start": 7,
        "end": 23
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 23
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
        "type": "FunctionDeclaration",
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "beta",
          "optional": false,
          "typeAnnotation": null,
          "start": 40,
          "end": 44
        },
        "generator": false,
        "async": false,
        "declare": false,
        "typeParameters": null,
        "params": [],
        "returnType": {
          "type": "TSTypeAnnotation",
          "typeAnnotation": {
            "type": "TSNumberKeyword",
            "start": 48,
            "end": 54
          },
          "start": 46,
          "end": 54
        },
        "body": {
          "type": "BlockStatement",
          "body": [
            {
              "type": "ReturnStatement",
              "argument": {
                "type": "Literal",
                "value": 2,
                "raw": "2",
                "start": 66,
                "end": 67
              },
              "start": 59,
              "end": 68
            }
          ],
          "start": 55,
          "end": 70
        },
        "expression": false,
        "start": 31,
        "end": 70
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 24,
      "end": 70
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
        "type": "ClassDeclaration",
        "decorators": [],
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "Gamma",
          "optional": false,
          "typeAnnotation": null,
          "start": 84,
          "end": 89
        },
        "typeParameters": null,
        "superClass": null,
        "superTypeArguments": null,
        "implements": [],
        "body": {
          "type": "ClassBody",
          "body": [],
          "start": 90,
          "end": 92
        },
        "abstract": false,
        "declare": false,
        "start": 78,
        "end": 92
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 71,
      "end": 92
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
        "type": "TSInterfaceDeclaration",
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "Delta",
          "optional": false,
          "typeAnnotation": null,
          "start": 110,
          "end": 115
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
                "name": "d",
                "optional": false,
                "typeAnnotation": null,
                "start": 120,
                "end": 121
              },
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSNumberKeyword",
                  "start": 123,
                  "end": 129
                },
                "start": 121,
                "end": 129
              },
              "accessibility": null,
              "static": false,
              "start": 120,
              "end": 130
            }
          ],
          "start": 116,
          "end": 132
        },
        "declare": false,
        "start": 100,
        "end": 132
      },
      "specifiers": [],
      "source": null,
      "exportKind": "type",
      "attributes": [],
      "start": 93,
      "end": 132
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 133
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
    "value": "const",
    "start": 7,
    "end": 12
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 13,
    "end": 18
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 19,
    "end": 20
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 21,
    "end": 22
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 22,
    "end": 23
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 24,
    "end": 30
  },
  {
    "type": "Keyword",
    "value": "function",
    "start": 31,
    "end": 39
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 40,
    "end": 44
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 44,
    "end": 45
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 45,
    "end": 46
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 46,
    "end": 47
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 48,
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
    "value": "return",
    "start": 59,
    "end": 65
  },
  {
    "type": "Numeric",
    "value": "2",
    "start": 66,
    "end": 67
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 67,
    "end": 68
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
    "start": 71,
    "end": 77
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 78,
    "end": 83
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 84,
    "end": 89
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 90,
    "end": 91
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 91,
    "end": 92
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 93,
    "end": 99
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 100,
    "end": 109
  },
  {
    "type": "Identifier",
    "value": "Delta",
    "start": 110,
    "end": 115
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 116,
    "end": 117
  },
  {
    "type": "Identifier",
    "value": "d",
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
    "value": "number",
    "start": 123,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 129,
    "end": 130
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 131,
    "end": 132
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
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
              "name": "omega",
              "optional": false,
              "typeAnnotation": null,
              "start": 13,
              "end": 18
            },
            "init": {
              "type": "Literal",
              "value": 3,
              "raw": "3",
              "start": 21,
              "end": 22
            },
            "definite": false,
            "start": 13,
            "end": 22
          }
        ],
        "declare": false,
        "start": 7,
        "end": 23
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 23
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": {
        "type": "ClassDeclaration",
        "decorators": [],
        "id": {
          "type": "Identifier",
          "decorators": [],
          "name": "Psi",
          "optional": false,
          "typeAnnotation": null,
          "start": 37,
          "end": 40
        },
        "typeParameters": null,
        "superClass": null,
        "superTypeArguments": null,
        "implements": [],
        "body": {
          "type": "ClassBody",
          "body": [],
          "start": 41,
          "end": 43
        },
        "abstract": false,
        "declare": false,
        "start": 31,
        "end": 43
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 24,
      "end": 43
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 44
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
    "value": "const",
    "start": 7,
    "end": 12
  },
  {
    "type": "Identifier",
    "value": "omega",
    "start": 13,
    "end": 18
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 19,
    "end": 20
  },
  {
    "type": "Numeric",
    "value": "3",
    "start": 21,
    "end": 22
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 22,
    "end": 23
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 24,
    "end": 30
  },
  {
    "type": "Keyword",
    "value": "class",
    "start": 31,
    "end": 36
  },
  {
    "type": "Identifier",
    "value": "Psi",
    "start": 37,
    "end": 40
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 41,
    "end": 42
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 42,
    "end": 43
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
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
              "name": "extraValue",
              "optional": false,
              "typeAnnotation": null,
              "start": 13,
              "end": 23
            },
            "init": {
              "type": "Literal",
              "value": 4,
              "raw": "4",
              "start": 26,
              "end": 27
            },
            "definite": false,
            "start": 13,
            "end": 27
          }
        ],
        "declare": false,
        "start": 7,
        "end": 28
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 28
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 29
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
    "value": "const",
    "start": 7,
    "end": 12
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 13,
    "end": 23
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 24,
    "end": 25
  },
  {
    "type": "Numeric",
    "value": "4",
    "start": 26,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 27,
    "end": 28
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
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
              "name": "otherValue",
              "optional": false,
              "typeAnnotation": null,
              "start": 13,
              "end": 23
            },
            "init": {
              "type": "Literal",
              "value": 5,
              "raw": "5",
              "start": 26,
              "end": 27
            },
            "definite": false,
            "start": 13,
            "end": 27
          }
        ],
        "declare": false,
        "start": 7,
        "end": 28
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 28
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 29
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
    "value": "const",
    "start": 7,
    "end": 12
  },
  {
    "type": "Identifier",
    "value": "otherValue",
    "start": 13,
    "end": 23
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 24,
    "end": 25
  },
  {
    "type": "Numeric",
    "value": "5",
    "start": 26,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 27,
    "end": 28
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportNamedDeclaration",
      "declaration": null,
      "specifiers": [
        {
          "type": "ExportSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "exported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "exportKind": "value",
          "start": 9,
          "end": 14
        },
        {
          "type": "ExportSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 21
          },
          "exported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 21
          },
          "exportKind": "value",
          "start": 16,
          "end": 21
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./values",
        "raw": "\"./values\"",
        "start": 29,
        "end": 39
      },
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 40
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 41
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 9,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 16,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 22,
    "end": 23
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 24,
    "end": 28
  },
  {
    "type": "String",
    "value": "\"./values\"",
    "start": 29,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 39,
    "end": 40
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportNamedDeclaration",
      "declaration": null,
      "specifiers": [
        {
          "type": "ExportSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "exported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "exportKind": "value",
          "start": 9,
          "end": 14
        },
        {
          "type": "ExportSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 21
          },
          "exported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 21
          },
          "exportKind": "value",
          "start": 16,
          "end": 21
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./values",
        "raw": "\"./values\"",
        "start": 29,
        "end": 39
      },
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 40
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 41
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 9,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 16,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 22,
    "end": 23
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 24,
    "end": 28
  },
  {
    "type": "String",
    "value": "\"./values\"",
    "start": 29,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 39,
    "end": 40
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
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "importKind": "value",
          "start": 9,
          "end": 14
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 20
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 20
          },
          "importKind": "value",
          "start": 16,
          "end": 20
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 22,
            "end": 27
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 22,
            "end": 27
          },
          "importKind": "value",
          "start": 22,
          "end": 27
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 29,
            "end": 39
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 29,
            "end": 39
          },
          "importKind": "value",
          "start": 29,
          "end": 39
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "own1",
            "optional": false,
            "typeAnnotation": null,
            "start": 41,
            "end": 45
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "own1",
            "optional": false,
            "typeAnnotation": null,
            "start": 41,
            "end": 45
          },
          "importKind": "value",
          "start": 41,
          "end": 45
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./importer1",
        "raw": "\"./importer1\"",
        "start": 53,
        "end": 66
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 0,
      "end": 67
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Delta",
            "optional": false,
            "typeAnnotation": null,
            "start": 82,
            "end": 87
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Delta",
            "optional": false,
            "typeAnnotation": null,
            "start": 82,
            "end": 87
          },
          "importKind": "value",
          "start": 82,
          "end": 87
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./importer1",
        "raw": "\"./importer1\"",
        "start": 95,
        "end": 108
      },
      "phase": null,
      "attributes": [],
      "importKind": "type",
      "start": 68,
      "end": 109
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportNamespaceSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "ns1",
            "optional": false,
            "typeAnnotation": null,
            "start": 122,
            "end": 125
          },
          "start": 117,
          "end": 125
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./importer1",
        "raw": "\"./importer1\"",
        "start": 131,
        "end": 144
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 110,
      "end": 145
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
              "name": "a1",
              "optional": false,
              "typeAnnotation": null,
              "start": 159,
              "end": 161
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "alpha",
              "optional": false,
              "typeAnnotation": null,
              "start": 164,
              "end": 169
            },
            "definite": false,
            "start": 159,
            "end": 169
          }
        ],
        "declare": false,
        "start": 153,
        "end": 170
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 146,
      "end": 170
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
              "name": "b1",
              "optional": false,
              "typeAnnotation": null,
              "start": 184,
              "end": 186
            },
            "init": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "beta",
                "optional": false,
                "typeAnnotation": null,
                "start": 189,
                "end": 193
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 189,
              "end": 195
            },
            "definite": false,
            "start": 184,
            "end": 195
          }
        ],
        "declare": false,
        "start": 178,
        "end": 196
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 171,
      "end": 196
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
              "name": "g1",
              "optional": false,
              "typeAnnotation": null,
              "start": 210,
              "end": 212
            },
            "init": {
              "type": "NewExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "Gamma",
                "optional": false,
                "typeAnnotation": null,
                "start": 219,
                "end": 224
              },
              "typeArguments": null,
              "arguments": [],
              "start": 215,
              "end": 226
            },
            "definite": false,
            "start": 210,
            "end": 226
          }
        ],
        "declare": false,
        "start": 204,
        "end": 227
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 197,
      "end": 227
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
              "name": "e1",
              "optional": false,
              "typeAnnotation": null,
              "start": 241,
              "end": 243
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "extraValue",
                "optional": false,
                "typeAnnotation": null,
                "start": 246,
                "end": 256
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "own1",
                "optional": false,
                "typeAnnotation": null,
                "start": 259,
                "end": 263
              },
              "start": 246,
              "end": 263
            },
            "definite": false,
            "start": 241,
            "end": 263
          }
        ],
        "declare": false,
        "start": 235,
        "end": 264
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 228,
      "end": 264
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
              "name": "d1",
              "optional": false,
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "Delta",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 282,
                    "end": 287
                  },
                  "typeArguments": null,
                  "start": 282,
                  "end": 287
                },
                "start": 280,
                "end": 287
              },
              "start": 278,
              "end": 287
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
                    "name": "d",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 292,
                    "end": 293
                  },
                  "value": {
                    "type": "Literal",
                    "value": 1,
                    "raw": "1",
                    "start": 295,
                    "end": 296
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 292,
                  "end": 296
                }
              ],
              "start": 290,
              "end": 298
            },
            "definite": false,
            "start": 278,
            "end": 298
          }
        ],
        "declare": false,
        "start": 272,
        "end": 299
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 265,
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
              "name": "n1",
              "optional": false,
              "typeAnnotation": null,
              "start": 313,
              "end": 315
            },
            "init": {
              "type": "MemberExpression",
              "object": {
                "type": "Identifier",
                "decorators": [],
                "name": "ns1",
                "optional": false,
                "typeAnnotation": null,
                "start": 318,
                "end": 321
              },
              "property": {
                "type": "Identifier",
                "decorators": [],
                "name": "alpha",
                "optional": false,
                "typeAnnotation": null,
                "start": 322,
                "end": 327
              },
              "optional": false,
              "computed": false,
              "start": 318,
              "end": 327
            },
            "definite": false,
            "start": 313,
            "end": 327
          }
        ],
        "declare": false,
        "start": 307,
        "end": 328
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 300,
      "end": 328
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
              "name": "n1b",
              "optional": false,
              "typeAnnotation": null,
              "start": 342,
              "end": 345
            },
            "init": {
              "type": "MemberExpression",
              "object": {
                "type": "Identifier",
                "decorators": [],
                "name": "ns1",
                "optional": false,
                "typeAnnotation": null,
                "start": 348,
                "end": 351
              },
              "property": {
                "type": "Identifier",
                "decorators": [],
                "name": "extraValue",
                "optional": false,
                "typeAnnotation": null,
                "start": 352,
                "end": 362
              },
              "optional": false,
              "computed": false,
              "start": 348,
              "end": 362
            },
            "definite": false,
            "start": 342,
            "end": 362
          }
        ],
        "declare": false,
        "start": 336,
        "end": 363
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 329,
      "end": 363
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 364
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 9,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 16,
    "end": 20
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 20,
    "end": 21
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 22,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 27,
    "end": 28
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 29,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 39,
    "end": 40
  },
  {
    "type": "Identifier",
    "value": "own1",
    "start": 41,
    "end": 45
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 46,
    "end": 47
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 48,
    "end": 52
  },
  {
    "type": "String",
    "value": "\"./importer1\"",
    "start": 53,
    "end": 66
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 66,
    "end": 67
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 68,
    "end": 74
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 75,
    "end": 79
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 80,
    "end": 81
  },
  {
    "type": "Identifier",
    "value": "Delta",
    "start": 82,
    "end": 87
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 88,
    "end": 89
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 90,
    "end": 94
  },
  {
    "type": "String",
    "value": "\"./importer1\"",
    "start": 95,
    "end": 108
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 108,
    "end": 109
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 110,
    "end": 116
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 117,
    "end": 118
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 119,
    "end": 121
  },
  {
    "type": "Identifier",
    "value": "ns1",
    "start": 122,
    "end": 125
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 126,
    "end": 130
  },
  {
    "type": "String",
    "value": "\"./importer1\"",
    "start": 131,
    "end": 144
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 144,
    "end": 145
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 146,
    "end": 152
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 153,
    "end": 158
  },
  {
    "type": "Identifier",
    "value": "a1",
    "start": 159,
    "end": 161
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 162,
    "end": 163
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 164,
    "end": 169
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 169,
    "end": 170
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 171,
    "end": 177
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 178,
    "end": 183
  },
  {
    "type": "Identifier",
    "value": "b1",
    "start": 184,
    "end": 186
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 187,
    "end": 188
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 189,
    "end": 193
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 193,
    "end": 194
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 194,
    "end": 195
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 195,
    "end": 196
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 197,
    "end": 203
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 204,
    "end": 209
  },
  {
    "type": "Identifier",
    "value": "g1",
    "start": 210,
    "end": 212
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 213,
    "end": 214
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 215,
    "end": 218
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 219,
    "end": 224
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 224,
    "end": 225
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 225,
    "end": 226
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 226,
    "end": 227
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 228,
    "end": 234
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 235,
    "end": 240
  },
  {
    "type": "Identifier",
    "value": "e1",
    "start": 241,
    "end": 243
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 244,
    "end": 245
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 246,
    "end": 256
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 257,
    "end": 258
  },
  {
    "type": "Identifier",
    "value": "own1",
    "start": 259,
    "end": 263
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 263,
    "end": 264
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 265,
    "end": 271
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 272,
    "end": 277
  },
  {
    "type": "Identifier",
    "value": "d1",
    "start": 278,
    "end": 280
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 280,
    "end": 281
  },
  {
    "type": "Identifier",
    "value": "Delta",
    "start": 282,
    "end": 287
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 288,
    "end": 289
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 290,
    "end": 291
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 292,
    "end": 293
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 293,
    "end": 294
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 295,
    "end": 296
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 297,
    "end": 298
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 298,
    "end": 299
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 300,
    "end": 306
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 307,
    "end": 312
  },
  {
    "type": "Identifier",
    "value": "n1",
    "start": 313,
    "end": 315
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 316,
    "end": 317
  },
  {
    "type": "Identifier",
    "value": "ns1",
    "start": 318,
    "end": 321
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 321,
    "end": 322
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 322,
    "end": 327
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 327,
    "end": 328
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 329,
    "end": 335
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 336,
    "end": 341
  },
  {
    "type": "Identifier",
    "value": "n1b",
    "start": 342,
    "end": 345
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 346,
    "end": 347
  },
  {
    "type": "Identifier",
    "value": "ns1",
    "start": 348,
    "end": 351
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 351,
    "end": 352
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 352,
    "end": 362
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 362,
    "end": 363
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
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "importKind": "value",
          "start": 9,
          "end": 14
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 20
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 20
          },
          "importKind": "value",
          "start": 16,
          "end": 20
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 22,
            "end": 27
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 22,
            "end": 27
          },
          "importKind": "value",
          "start": 22,
          "end": 27
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 29,
            "end": 39
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 29,
            "end": 39
          },
          "importKind": "value",
          "start": 29,
          "end": 39
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "otherValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 41,
            "end": 51
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "otherValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 41,
            "end": 51
          },
          "importKind": "value",
          "start": 41,
          "end": 51
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./importer2",
        "raw": "\"./importer2\"",
        "start": 59,
        "end": 72
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 0,
      "end": 73
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportNamespaceSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "ns2",
            "optional": false,
            "typeAnnotation": null,
            "start": 86,
            "end": 89
          },
          "start": 81,
          "end": 89
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./importer2",
        "raw": "\"./importer2\"",
        "start": 95,
        "end": 108
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 74,
      "end": 109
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
              "name": "a2",
              "optional": false,
              "typeAnnotation": null,
              "start": 123,
              "end": 125
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "alpha",
              "optional": false,
              "typeAnnotation": null,
              "start": 128,
              "end": 133
            },
            "definite": false,
            "start": 123,
            "end": 133
          }
        ],
        "declare": false,
        "start": 117,
        "end": 134
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 110,
      "end": 134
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
              "name": "b2",
              "optional": false,
              "typeAnnotation": null,
              "start": 148,
              "end": 150
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "beta",
              "optional": false,
              "typeAnnotation": null,
              "start": 153,
              "end": 157
            },
            "definite": false,
            "start": 148,
            "end": 157
          }
        ],
        "declare": false,
        "start": 142,
        "end": 158
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 135,
      "end": 158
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
              "name": "g2",
              "optional": false,
              "typeAnnotation": null,
              "start": 172,
              "end": 174
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "Gamma",
              "optional": false,
              "typeAnnotation": null,
              "start": 177,
              "end": 182
            },
            "definite": false,
            "start": 172,
            "end": 182
          }
        ],
        "declare": false,
        "start": 166,
        "end": 183
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 159,
      "end": 183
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
              "name": "e2",
              "optional": false,
              "typeAnnotation": null,
              "start": 197,
              "end": 199
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "extraValue",
                "optional": false,
                "typeAnnotation": null,
                "start": 202,
                "end": 212
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "otherValue",
                "optional": false,
                "typeAnnotation": null,
                "start": 215,
                "end": 225
              },
              "start": 202,
              "end": 225
            },
            "definite": false,
            "start": 197,
            "end": 225
          }
        ],
        "declare": false,
        "start": 191,
        "end": 226
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 184,
      "end": 226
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
              "name": "n2",
              "optional": false,
              "typeAnnotation": null,
              "start": 240,
              "end": 242
            },
            "init": {
              "type": "MemberExpression",
              "object": {
                "type": "Identifier",
                "decorators": [],
                "name": "ns2",
                "optional": false,
                "typeAnnotation": null,
                "start": 245,
                "end": 248
              },
              "property": {
                "type": "Identifier",
                "decorators": [],
                "name": "beta",
                "optional": false,
                "typeAnnotation": null,
                "start": 249,
                "end": 253
              },
              "optional": false,
              "computed": false,
              "start": 245,
              "end": 253
            },
            "definite": false,
            "start": 240,
            "end": 253
          }
        ],
        "declare": false,
        "start": 234,
        "end": 254
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 227,
      "end": 254
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 255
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 9,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 16,
    "end": 20
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 20,
    "end": 21
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 22,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 27,
    "end": 28
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 29,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 39,
    "end": 40
  },
  {
    "type": "Identifier",
    "value": "otherValue",
    "start": 41,
    "end": 51
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 52,
    "end": 53
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 54,
    "end": 58
  },
  {
    "type": "String",
    "value": "\"./importer2\"",
    "start": 59,
    "end": 72
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 72,
    "end": 73
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 74,
    "end": 80
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 81,
    "end": 82
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 83,
    "end": 85
  },
  {
    "type": "Identifier",
    "value": "ns2",
    "start": 86,
    "end": 89
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 90,
    "end": 94
  },
  {
    "type": "String",
    "value": "\"./importer2\"",
    "start": 95,
    "end": 108
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 108,
    "end": 109
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 110,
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
    "value": "a2",
    "start": 123,
    "end": 125
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 126,
    "end": 127
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 128,
    "end": 133
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 133,
    "end": 134
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 135,
    "end": 141
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 142,
    "end": 147
  },
  {
    "type": "Identifier",
    "value": "b2",
    "start": 148,
    "end": 150
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 151,
    "end": 152
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 153,
    "end": 157
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 157,
    "end": 158
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 159,
    "end": 165
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 166,
    "end": 171
  },
  {
    "type": "Identifier",
    "value": "g2",
    "start": 172,
    "end": 174
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 175,
    "end": 176
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 177,
    "end": 182
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 182,
    "end": 183
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 184,
    "end": 190
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 191,
    "end": 196
  },
  {
    "type": "Identifier",
    "value": "e2",
    "start": 197,
    "end": 199
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 200,
    "end": 201
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 202,
    "end": 212
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 213,
    "end": 214
  },
  {
    "type": "Identifier",
    "value": "otherValue",
    "start": 215,
    "end": 225
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 225,
    "end": 226
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 227,
    "end": 233
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 234,
    "end": 239
  },
  {
    "type": "Identifier",
    "value": "n2",
    "start": 240,
    "end": 242
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 243,
    "end": 244
  },
  {
    "type": "Identifier",
    "value": "ns2",
    "start": 245,
    "end": 248
  },
  {
    "type": "Punctuator",
    "value": ".",
    "start": 248,
    "end": 249
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 249,
    "end": 253
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 253,
    "end": 254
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
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "importKind": "value",
          "start": 9,
          "end": 14
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 20
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 20
          },
          "importKind": "value",
          "start": 16,
          "end": 20
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./importer3",
        "raw": "\"./importer3\"",
        "start": 28,
        "end": 41
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 0,
      "end": 42
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "omega",
            "optional": false,
            "typeAnnotation": null,
            "start": 52,
            "end": 57
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "omega",
            "optional": false,
            "typeAnnotation": null,
            "start": 52,
            "end": 57
          },
          "importKind": "value",
          "start": 52,
          "end": 57
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Psi",
            "optional": false,
            "typeAnnotation": null,
            "start": 59,
            "end": 62
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Psi",
            "optional": false,
            "typeAnnotation": null,
            "start": 59,
            "end": 62
          },
          "importKind": "value",
          "start": 59,
          "end": 62
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 64,
            "end": 69
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 64,
            "end": 69
          },
          "importKind": "value",
          "start": 64,
          "end": 69
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./importer4",
        "raw": "\"./importer4\"",
        "start": 77,
        "end": 90
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 43,
      "end": 91
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "omega",
            "optional": false,
            "typeAnnotation": null,
            "start": 101,
            "end": 106
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "omega2",
            "optional": false,
            "typeAnnotation": null,
            "start": 110,
            "end": 116
          },
          "importKind": "value",
          "start": 101,
          "end": 116
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Psi",
            "optional": false,
            "typeAnnotation": null,
            "start": 118,
            "end": 121
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Psi2",
            "optional": false,
            "typeAnnotation": null,
            "start": 125,
            "end": 129
          },
          "importKind": "value",
          "start": 118,
          "end": 129
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 131,
            "end": 136
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha2",
            "optional": false,
            "typeAnnotation": null,
            "start": 140,
            "end": 146
          },
          "importKind": "value",
          "start": 131,
          "end": 146
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 148,
            "end": 158
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 148,
            "end": 158
          },
          "importKind": "value",
          "start": 148,
          "end": 158
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./both",
        "raw": "\"./both\"",
        "start": 166,
        "end": 174
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 92,
      "end": 175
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
              "name": "a3",
              "optional": false,
              "typeAnnotation": null,
              "start": 189,
              "end": 191
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "alpha",
              "optional": false,
              "typeAnnotation": null,
              "start": 194,
              "end": 199
            },
            "definite": false,
            "start": 189,
            "end": 199
          }
        ],
        "declare": false,
        "start": 183,
        "end": 200
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 176,
      "end": 200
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
              "name": "b3",
              "optional": false,
              "typeAnnotation": null,
              "start": 214,
              "end": 216
            },
            "init": {
              "type": "CallExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "beta",
                "optional": false,
                "typeAnnotation": null,
                "start": 219,
                "end": 223
              },
              "typeArguments": null,
              "arguments": [],
              "optional": false,
              "start": 219,
              "end": 225
            },
            "definite": false,
            "start": 214,
            "end": 225
          }
        ],
        "declare": false,
        "start": 208,
        "end": 226
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 201,
      "end": 226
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
              "name": "o3",
              "optional": false,
              "typeAnnotation": null,
              "start": 240,
              "end": 242
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "omega",
              "optional": false,
              "typeAnnotation": null,
              "start": 245,
              "end": 250
            },
            "definite": false,
            "start": 240,
            "end": 250
          }
        ],
        "declare": false,
        "start": 234,
        "end": 251
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 227,
      "end": 251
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
              "name": "p3",
              "optional": false,
              "typeAnnotation": null,
              "start": 265,
              "end": 267
            },
            "init": {
              "type": "NewExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "Psi",
                "optional": false,
                "typeAnnotation": null,
                "start": 274,
                "end": 277
              },
              "typeArguments": null,
              "arguments": [],
              "start": 270,
              "end": 279
            },
            "definite": false,
            "start": 265,
            "end": 279
          }
        ],
        "declare": false,
        "start": 259,
        "end": 280
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 252,
      "end": 280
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
              "name": "g3",
              "optional": false,
              "typeAnnotation": null,
              "start": 294,
              "end": 296
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "Gamma",
              "optional": false,
              "typeAnnotation": null,
              "start": 299,
              "end": 304
            },
            "definite": false,
            "start": 294,
            "end": 304
          }
        ],
        "declare": false,
        "start": 288,
        "end": 305
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 281,
      "end": 305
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
              "name": "o4",
              "optional": false,
              "typeAnnotation": null,
              "start": 319,
              "end": 321
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "omega2",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 324,
                  "end": 330
                },
                "operator": "+",
                "right": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "alpha2",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 333,
                  "end": 339
                },
                "start": 324,
                "end": 339
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "extraValue",
                "optional": false,
                "typeAnnotation": null,
                "start": 342,
                "end": 352
              },
              "start": 324,
              "end": 352
            },
            "definite": false,
            "start": 319,
            "end": 352
          }
        ],
        "declare": false,
        "start": 313,
        "end": 353
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 306,
      "end": 353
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
              "name": "p4",
              "optional": false,
              "typeAnnotation": null,
              "start": 367,
              "end": 369
            },
            "init": {
              "type": "NewExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "Psi2",
                "optional": false,
                "typeAnnotation": null,
                "start": 376,
                "end": 380
              },
              "typeArguments": null,
              "arguments": [],
              "start": 372,
              "end": 382
            },
            "definite": false,
            "start": 367,
            "end": 382
          }
        ],
        "declare": false,
        "start": 361,
        "end": 383
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 354,
      "end": 383
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 384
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 9,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 16,
    "end": 20
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 21,
    "end": 22
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 23,
    "end": 27
  },
  {
    "type": "String",
    "value": "\"./importer3\"",
    "start": 28,
    "end": 41
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 41,
    "end": 42
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 43,
    "end": 49
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 50,
    "end": 51
  },
  {
    "type": "Identifier",
    "value": "omega",
    "start": 52,
    "end": 57
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 57,
    "end": 58
  },
  {
    "type": "Identifier",
    "value": "Psi",
    "start": 59,
    "end": 62
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 62,
    "end": 63
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 64,
    "end": 69
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 70,
    "end": 71
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 72,
    "end": 76
  },
  {
    "type": "String",
    "value": "\"./importer4\"",
    "start": 77,
    "end": 90
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 90,
    "end": 91
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 92,
    "end": 98
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 99,
    "end": 100
  },
  {
    "type": "Identifier",
    "value": "omega",
    "start": 101,
    "end": 106
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 107,
    "end": 109
  },
  {
    "type": "Identifier",
    "value": "omega2",
    "start": 110,
    "end": 116
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 116,
    "end": 117
  },
  {
    "type": "Identifier",
    "value": "Psi",
    "start": 118,
    "end": 121
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 122,
    "end": 124
  },
  {
    "type": "Identifier",
    "value": "Psi2",
    "start": 125,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 129,
    "end": 130
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 131,
    "end": 136
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 137,
    "end": 139
  },
  {
    "type": "Identifier",
    "value": "alpha2",
    "start": 140,
    "end": 146
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 146,
    "end": 147
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 148,
    "end": 158
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 159,
    "end": 160
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 161,
    "end": 165
  },
  {
    "type": "String",
    "value": "\"./both\"",
    "start": 166,
    "end": 174
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 174,
    "end": 175
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 176,
    "end": 182
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 183,
    "end": 188
  },
  {
    "type": "Identifier",
    "value": "a3",
    "start": 189,
    "end": 191
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 192,
    "end": 193
  },
  {
    "type": "Identifier",
    "value": "alpha",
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
    "value": "export",
    "start": 201,
    "end": 207
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 208,
    "end": 213
  },
  {
    "type": "Identifier",
    "value": "b3",
    "start": 214,
    "end": 216
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 217,
    "end": 218
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 219,
    "end": 223
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 223,
    "end": 224
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 224,
    "end": 225
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 225,
    "end": 226
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 227,
    "end": 233
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 234,
    "end": 239
  },
  {
    "type": "Identifier",
    "value": "o3",
    "start": 240,
    "end": 242
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 243,
    "end": 244
  },
  {
    "type": "Identifier",
    "value": "omega",
    "start": 245,
    "end": 250
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 250,
    "end": 251
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 252,
    "end": 258
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 259,
    "end": 264
  },
  {
    "type": "Identifier",
    "value": "p3",
    "start": 265,
    "end": 267
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 268,
    "end": 269
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 270,
    "end": 273
  },
  {
    "type": "Identifier",
    "value": "Psi",
    "start": 274,
    "end": 277
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 277,
    "end": 278
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 278,
    "end": 279
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 279,
    "end": 280
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 281,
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
    "value": "g3",
    "start": 294,
    "end": 296
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 297,
    "end": 298
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 299,
    "end": 304
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 304,
    "end": 305
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 306,
    "end": 312
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 313,
    "end": 318
  },
  {
    "type": "Identifier",
    "value": "o4",
    "start": 319,
    "end": 321
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 322,
    "end": 323
  },
  {
    "type": "Identifier",
    "value": "omega2",
    "start": 324,
    "end": 330
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 331,
    "end": 332
  },
  {
    "type": "Identifier",
    "value": "alpha2",
    "start": 333,
    "end": 339
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 340,
    "end": 341
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 342,
    "end": 352
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 352,
    "end": 353
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 354,
    "end": 360
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 361,
    "end": 366
  },
  {
    "type": "Identifier",
    "value": "p4",
    "start": 367,
    "end": 369
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 370,
    "end": 371
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 372,
    "end": 375
  },
  {
    "type": "Identifier",
    "value": "Psi2",
    "start": 376,
    "end": 380
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 380,
    "end": 381
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 381,
    "end": 382
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 382,
    "end": 383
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
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 14
          },
          "importKind": "value",
          "start": 9,
          "end": 14
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 21
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 16,
            "end": 21
          },
          "importKind": "value",
          "start": 16,
          "end": 21
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./dup",
        "raw": "\"./dup\"",
        "start": 29,
        "end": 36
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 0,
      "end": 37
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 47,
            "end": 52
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha2",
            "optional": false,
            "typeAnnotation": null,
            "start": 56,
            "end": 62
          },
          "importKind": "value",
          "start": 47,
          "end": 62
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 64,
            "end": 69
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma2",
            "optional": false,
            "typeAnnotation": null,
            "start": 73,
            "end": 79
          },
          "importKind": "value",
          "start": 64,
          "end": 79
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./dup-outer",
        "raw": "\"./dup-outer\"",
        "start": 87,
        "end": 100
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 38,
      "end": 101
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromA",
            "optional": false,
            "typeAnnotation": null,
            "start": 111,
            "end": 116
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromA",
            "optional": false,
            "typeAnnotation": null,
            "start": 111,
            "end": 116
          },
          "importKind": "value",
          "start": 111,
          "end": 116
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromB",
            "optional": false,
            "typeAnnotation": null,
            "start": 118,
            "end": 123
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromB",
            "optional": false,
            "typeAnnotation": null,
            "start": 118,
            "end": 123
          },
          "importKind": "value",
          "start": 118,
          "end": 123
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./cyc-b",
        "raw": "\"./cyc-b\"",
        "start": 131,
        "end": 140
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 102,
      "end": 141
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromA",
            "optional": false,
            "typeAnnotation": null,
            "start": 151,
            "end": 156
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromA2",
            "optional": false,
            "typeAnnotation": null,
            "start": 160,
            "end": 166
          },
          "importKind": "value",
          "start": 151,
          "end": 166
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromB",
            "optional": false,
            "typeAnnotation": null,
            "start": 168,
            "end": 173
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "fromB2",
            "optional": false,
            "typeAnnotation": null,
            "start": 177,
            "end": 183
          },
          "importKind": "value",
          "start": 168,
          "end": 183
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./cyc-a",
        "raw": "\"./cyc-a\"",
        "start": 191,
        "end": 200
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 142,
      "end": 201
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "legacyValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 211,
            "end": 222
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "legacyValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 211,
            "end": 222
          },
          "importKind": "value",
          "start": 211,
          "end": 222
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 224,
            "end": 234
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 224,
            "end": 234
          },
          "importKind": "value",
          "start": 224,
          "end": 234
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./legacy-hub",
        "raw": "\"./legacy-hub\"",
        "start": 242,
        "end": 256
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 202,
      "end": 257
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "LegacyOptions",
            "optional": false,
            "typeAnnotation": null,
            "start": 272,
            "end": 285
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "LegacyOptions",
            "optional": false,
            "typeAnnotation": null,
            "start": 272,
            "end": 285
          },
          "importKind": "value",
          "start": 272,
          "end": 285
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./legacy-hub",
        "raw": "\"./legacy-hub\"",
        "start": 293,
        "end": 307
      },
      "phase": null,
      "attributes": [],
      "importKind": "type",
      "start": 258,
      "end": 308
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
              "name": "a4",
              "optional": false,
              "typeAnnotation": null,
              "start": 322,
              "end": 324
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "alpha",
                "optional": false,
                "typeAnnotation": null,
                "start": 327,
                "end": 332
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "alpha2",
                "optional": false,
                "typeAnnotation": null,
                "start": 335,
                "end": 341
              },
              "start": 327,
              "end": 341
            },
            "definite": false,
            "start": 322,
            "end": 341
          }
        ],
        "declare": false,
        "start": 316,
        "end": 342
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 309,
      "end": 342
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
              "name": "g4",
              "optional": false,
              "typeAnnotation": null,
              "start": 356,
              "end": 358
            },
            "init": {
              "type": "NewExpression",
              "callee": {
                "type": "Identifier",
                "decorators": [],
                "name": "Gamma",
                "optional": false,
                "typeAnnotation": null,
                "start": 365,
                "end": 370
              },
              "typeArguments": null,
              "arguments": [],
              "start": 361,
              "end": 372
            },
            "definite": false,
            "start": 356,
            "end": 372
          }
        ],
        "declare": false,
        "start": 350,
        "end": 373
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 343,
      "end": 373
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
              "name": "g5",
              "optional": false,
              "typeAnnotation": null,
              "start": 387,
              "end": 389
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "Gamma2",
              "optional": false,
              "typeAnnotation": null,
              "start": 392,
              "end": 398
            },
            "definite": false,
            "start": 387,
            "end": 398
          }
        ],
        "declare": false,
        "start": 381,
        "end": 399
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 374,
      "end": 399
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
              "name": "c4",
              "optional": false,
              "typeAnnotation": null,
              "start": 413,
              "end": 415
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "BinaryExpression",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "fromA",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 418,
                    "end": 423
                  },
                  "operator": "+",
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "fromB",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 426,
                    "end": 431
                  },
                  "start": 418,
                  "end": 431
                },
                "operator": "+",
                "right": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "fromA2",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 434,
                  "end": 440
                },
                "start": 418,
                "end": 440
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "fromB2",
                "optional": false,
                "typeAnnotation": null,
                "start": 443,
                "end": 449
              },
              "start": 418,
              "end": 449
            },
            "definite": false,
            "start": 413,
            "end": 449
          }
        ],
        "declare": false,
        "start": 407,
        "end": 450
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 400,
      "end": 450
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
              "name": "l4",
              "optional": false,
              "typeAnnotation": null,
              "start": 464,
              "end": 466
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "legacyValue",
                "optional": false,
                "typeAnnotation": null,
                "start": 469,
                "end": 480
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "extraValue",
                "optional": false,
                "typeAnnotation": null,
                "start": 483,
                "end": 493
              },
              "start": 469,
              "end": 493
            },
            "definite": false,
            "start": 464,
            "end": 493
          }
        ],
        "declare": false,
        "start": 458,
        "end": 494
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 451,
      "end": 494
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
              "name": "o5",
              "optional": false,
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "LegacyOptions",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 512,
                    "end": 525
                  },
                  "typeArguments": null,
                  "start": 512,
                  "end": 525
                },
                "start": 510,
                "end": 525
              },
              "start": 508,
              "end": 525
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
                    "name": "on",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 530,
                    "end": 532
                  },
                  "value": {
                    "type": "Literal",
                    "value": true,
                    "raw": "true",
                    "start": 534,
                    "end": 538
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 530,
                  "end": 538
                }
              ],
              "start": 528,
              "end": 540
            },
            "definite": false,
            "start": 508,
            "end": 540
          }
        ],
        "declare": false,
        "start": 502,
        "end": 541
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 495,
      "end": 541
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 542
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 9,
    "end": 14
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 14,
    "end": 15
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 16,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 22,
    "end": 23
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 24,
    "end": 28
  },
  {
    "type": "String",
    "value": "\"./dup\"",
    "start": 29,
    "end": 36
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 36,
    "end": 37
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 38,
    "end": 44
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 45,
    "end": 46
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 47,
    "end": 52
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 53,
    "end": 55
  },
  {
    "type": "Identifier",
    "value": "alpha2",
    "start": 56,
    "end": 62
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 62,
    "end": 63
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 64,
    "end": 69
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 70,
    "end": 72
  },
  {
    "type": "Identifier",
    "value": "Gamma2",
    "start": 73,
    "end": 79
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 80,
    "end": 81
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 82,
    "end": 86
  },
  {
    "type": "String",
    "value": "\"./dup-outer\"",
    "start": 87,
    "end": 100
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 100,
    "end": 101
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 102,
    "end": 108
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 109,
    "end": 110
  },
  {
    "type": "Identifier",
    "value": "fromA",
    "start": 111,
    "end": 116
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 116,
    "end": 117
  },
  {
    "type": "Identifier",
    "value": "fromB",
    "start": 118,
    "end": 123
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 124,
    "end": 125
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 126,
    "end": 130
  },
  {
    "type": "String",
    "value": "\"./cyc-b\"",
    "start": 131,
    "end": 140
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 140,
    "end": 141
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 142,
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
    "value": "fromA",
    "start": 151,
    "end": 156
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 157,
    "end": 159
  },
  {
    "type": "Identifier",
    "value": "fromA2",
    "start": 160,
    "end": 166
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 166,
    "end": 167
  },
  {
    "type": "Identifier",
    "value": "fromB",
    "start": 168,
    "end": 173
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 174,
    "end": 176
  },
  {
    "type": "Identifier",
    "value": "fromB2",
    "start": 177,
    "end": 183
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 184,
    "end": 185
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 186,
    "end": 190
  },
  {
    "type": "String",
    "value": "\"./cyc-a\"",
    "start": 191,
    "end": 200
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 200,
    "end": 201
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 202,
    "end": 208
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 209,
    "end": 210
  },
  {
    "type": "Identifier",
    "value": "legacyValue",
    "start": 211,
    "end": 222
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 222,
    "end": 223
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 224,
    "end": 234
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 235,
    "end": 236
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 237,
    "end": 241
  },
  {
    "type": "String",
    "value": "\"./legacy-hub\"",
    "start": 242,
    "end": 256
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 256,
    "end": 257
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 258,
    "end": 264
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 265,
    "end": 269
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 270,
    "end": 271
  },
  {
    "type": "Identifier",
    "value": "LegacyOptions",
    "start": 272,
    "end": 285
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 286,
    "end": 287
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 288,
    "end": 292
  },
  {
    "type": "String",
    "value": "\"./legacy-hub\"",
    "start": 293,
    "end": 307
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 307,
    "end": 308
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 309,
    "end": 315
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 316,
    "end": 321
  },
  {
    "type": "Identifier",
    "value": "a4",
    "start": 322,
    "end": 324
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 325,
    "end": 326
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 327,
    "end": 332
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 333,
    "end": 334
  },
  {
    "type": "Identifier",
    "value": "alpha2",
    "start": 335,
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
    "value": "export",
    "start": 343,
    "end": 349
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 350,
    "end": 355
  },
  {
    "type": "Identifier",
    "value": "g4",
    "start": 356,
    "end": 358
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 359,
    "end": 360
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 361,
    "end": 364
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 365,
    "end": 370
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 370,
    "end": 371
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 371,
    "end": 372
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 372,
    "end": 373
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 374,
    "end": 380
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 381,
    "end": 386
  },
  {
    "type": "Identifier",
    "value": "g5",
    "start": 387,
    "end": 389
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 390,
    "end": 391
  },
  {
    "type": "Identifier",
    "value": "Gamma2",
    "start": 392,
    "end": 398
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 398,
    "end": 399
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 400,
    "end": 406
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 407,
    "end": 412
  },
  {
    "type": "Identifier",
    "value": "c4",
    "start": 413,
    "end": 415
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 416,
    "end": 417
  },
  {
    "type": "Identifier",
    "value": "fromA",
    "start": 418,
    "end": 423
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 424,
    "end": 425
  },
  {
    "type": "Identifier",
    "value": "fromB",
    "start": 426,
    "end": 431
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 432,
    "end": 433
  },
  {
    "type": "Identifier",
    "value": "fromA2",
    "start": 434,
    "end": 440
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 441,
    "end": 442
  },
  {
    "type": "Identifier",
    "value": "fromB2",
    "start": 443,
    "end": 449
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 449,
    "end": 450
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 451,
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
    "value": "l4",
    "start": 464,
    "end": 466
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 467,
    "end": 468
  },
  {
    "type": "Identifier",
    "value": "legacyValue",
    "start": 469,
    "end": 480
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 481,
    "end": 482
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 483,
    "end": 493
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 493,
    "end": 494
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 495,
    "end": 501
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 502,
    "end": 507
  },
  {
    "type": "Identifier",
    "value": "o5",
    "start": 508,
    "end": 510
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 510,
    "end": 511
  },
  {
    "type": "Identifier",
    "value": "LegacyOptions",
    "start": 512,
    "end": 525
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 526,
    "end": 527
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 528,
    "end": 529
  },
  {
    "type": "Identifier",
    "value": "on",
    "start": 530,
    "end": 532
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 532,
    "end": 533
  },
  {
    "type": "Boolean",
    "value": "true",
    "start": 534,
    "end": 538
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 539,
    "end": 540
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 540,
    "end": 541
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
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 19
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "e5",
            "optional": false,
            "typeAnnotation": null,
            "start": 23,
            "end": 25
          },
          "importKind": "value",
          "start": 9,
          "end": 25
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./hub-cancels",
        "raw": "\"./hub-cancels\"",
        "start": 33,
        "end": 48
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 0,
      "end": 49
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 59,
            "end": 64
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "ca",
            "optional": false,
            "typeAnnotation": null,
            "start": 68,
            "end": 70
          },
          "importKind": "value",
          "start": 59,
          "end": 70
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 72,
            "end": 77
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "cg",
            "optional": false,
            "typeAnnotation": null,
            "start": 81,
            "end": 83
          },
          "importKind": "value",
          "start": 72,
          "end": 83
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./cancelled-a",
        "raw": "\"./cancelled-a\"",
        "start": 91,
        "end": 106
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 50,
      "end": 107
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 117,
            "end": 122
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "cba",
            "optional": false,
            "typeAnnotation": null,
            "start": 126,
            "end": 129
          },
          "importKind": "value",
          "start": 117,
          "end": 129
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Gamma",
            "optional": false,
            "typeAnnotation": null,
            "start": 131,
            "end": 136
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "cbg",
            "optional": false,
            "typeAnnotation": null,
            "start": 140,
            "end": 143
          },
          "importKind": "value",
          "start": 131,
          "end": 143
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./cancelled-b",
        "raw": "\"./cancelled-b\"",
        "start": 151,
        "end": 166
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 108,
      "end": 167
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 177,
            "end": 187
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "tw",
            "optional": false,
            "typeAnnotation": null,
            "start": 191,
            "end": 193
          },
          "importKind": "value",
          "start": 177,
          "end": 193
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "Delta",
            "optional": false,
            "typeAnnotation": null,
            "start": 195,
            "end": 200
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "TwDelta",
            "optional": false,
            "typeAnnotation": null,
            "start": 204,
            "end": 211
          },
          "importKind": "value",
          "start": 195,
          "end": 211
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./type-wrapper",
        "raw": "\"./type-wrapper\"",
        "start": 219,
        "end": 235
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 168,
      "end": 236
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 246,
            "end": 256
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "dv",
            "optional": false,
            "typeAnnotation": null,
            "start": 260,
            "end": 262
          },
          "importKind": "value",
          "start": 246,
          "end": 262
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./diamond",
        "raw": "\"./diamond\"",
        "start": 270,
        "end": 281
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 237,
      "end": 282
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "deepValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 292,
            "end": 301
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "dm",
            "optional": false,
            "typeAnnotation": null,
            "start": 305,
            "end": 307
          },
          "importKind": "value",
          "start": 292,
          "end": 307
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "omega",
            "optional": false,
            "typeAnnotation": null,
            "start": 309,
            "end": 314
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "dmo",
            "optional": false,
            "typeAnnotation": null,
            "start": 318,
            "end": 321
          },
          "importKind": "value",
          "start": 309,
          "end": 321
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./diamond-mid",
        "raw": "\"./diamond-mid\"",
        "start": 329,
        "end": 344
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 283,
      "end": 345
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 355,
            "end": 360
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "saa",
            "optional": false,
            "typeAnnotation": null,
            "start": 364,
            "end": 367
          },
          "importKind": "value",
          "start": 355,
          "end": 367
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 369,
            "end": 373
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "sab",
            "optional": false,
            "typeAnnotation": null,
            "start": 377,
            "end": 380
          },
          "importKind": "value",
          "start": 369,
          "end": 380
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./sibling-after",
        "raw": "\"./sibling-after\"",
        "start": 388,
        "end": 405
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 346,
      "end": 406
    },
    {
      "type": "ImportDeclaration",
      "specifiers": [
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "alpha",
            "optional": false,
            "typeAnnotation": null,
            "start": 416,
            "end": 421
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "sba",
            "optional": false,
            "typeAnnotation": null,
            "start": 425,
            "end": 428
          },
          "importKind": "value",
          "start": 416,
          "end": 428
        },
        {
          "type": "ImportSpecifier",
          "imported": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 430,
            "end": 434
          },
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "sbb",
            "optional": false,
            "typeAnnotation": null,
            "start": 438,
            "end": 441
          },
          "importKind": "value",
          "start": 430,
          "end": 441
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./sibling-before",
        "raw": "\"./sibling-before\"",
        "start": 449,
        "end": 467
      },
      "phase": null,
      "attributes": [],
      "importKind": "value",
      "start": 407,
      "end": 468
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
              "name": "v5",
              "optional": false,
              "typeAnnotation": null,
              "start": 482,
              "end": 484
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "BinaryExpression",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "e5",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 487,
                    "end": 489
                  },
                  "operator": "+",
                  "right": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "ca",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 492,
                    "end": 494
                  },
                  "start": 487,
                  "end": 494
                },
                "operator": "+",
                "right": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "cba",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 497,
                  "end": 500
                },
                "start": 487,
                "end": 500
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "dv",
                "optional": false,
                "typeAnnotation": null,
                "start": 503,
                "end": 505
              },
              "start": 487,
              "end": 505
            },
            "definite": false,
            "start": 482,
            "end": 505
          }
        ],
        "declare": false,
        "start": 476,
        "end": 506
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 469,
      "end": 506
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
              "name": "g5",
              "optional": false,
              "typeAnnotation": null,
              "start": 520,
              "end": 522
            },
            "init": {
              "type": "ArrayExpression",
              "elements": [
                {
                  "type": "NewExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "cg",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 530,
                    "end": 532
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "start": 526,
                  "end": 534
                },
                {
                  "type": "NewExpression",
                  "callee": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "cbg",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 540,
                    "end": 543
                  },
                  "typeArguments": null,
                  "arguments": [],
                  "start": 536,
                  "end": 545
                }
              ],
              "start": 525,
              "end": 546
            },
            "definite": false,
            "start": 520,
            "end": 546
          }
        ],
        "declare": false,
        "start": 514,
        "end": 547
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 507,
      "end": 547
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
              "name": "t5",
              "optional": false,
              "typeAnnotation": null,
              "start": 561,
              "end": 563
            },
            "init": {
              "type": "Identifier",
              "decorators": [],
              "name": "tw",
              "optional": false,
              "typeAnnotation": null,
              "start": 566,
              "end": 568
            },
            "definite": false,
            "start": 561,
            "end": 568
          }
        ],
        "declare": false,
        "start": 555,
        "end": 569
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 548,
      "end": 569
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
              "name": "td5",
              "optional": false,
              "typeAnnotation": {
                "type": "TSTypeAnnotation",
                "typeAnnotation": {
                  "type": "TSTypeReference",
                  "typeName": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "TwDelta",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 588,
                    "end": 595
                  },
                  "typeArguments": null,
                  "start": 588,
                  "end": 595
                },
                "start": 586,
                "end": 595
              },
              "start": 583,
              "end": 595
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
                    "name": "d",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 600,
                    "end": 601
                  },
                  "value": {
                    "type": "Literal",
                    "value": 5,
                    "raw": "5",
                    "start": 603,
                    "end": 604
                  },
                  "method": false,
                  "shorthand": false,
                  "computed": false,
                  "optional": false,
                  "start": 600,
                  "end": 604
                }
              ],
              "start": 598,
              "end": 606
            },
            "definite": false,
            "start": 583,
            "end": 606
          }
        ],
        "declare": false,
        "start": 577,
        "end": 607
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 570,
      "end": 607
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
              "name": "m5",
              "optional": false,
              "typeAnnotation": null,
              "start": 621,
              "end": 623
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "Identifier",
                "decorators": [],
                "name": "dm",
                "optional": false,
                "typeAnnotation": null,
                "start": 626,
                "end": 628
              },
              "operator": "+",
              "right": {
                "type": "Identifier",
                "decorators": [],
                "name": "dmo",
                "optional": false,
                "typeAnnotation": null,
                "start": 631,
                "end": 634
              },
              "start": 626,
              "end": 634
            },
            "definite": false,
            "start": 621,
            "end": 634
          }
        ],
        "declare": false,
        "start": 615,
        "end": 635
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 608,
      "end": 635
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
              "name": "s5",
              "optional": false,
              "typeAnnotation": null,
              "start": 649,
              "end": 651
            },
            "init": {
              "type": "BinaryExpression",
              "left": {
                "type": "BinaryExpression",
                "left": {
                  "type": "BinaryExpression",
                  "left": {
                    "type": "Identifier",
                    "decorators": [],
                    "name": "saa",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 654,
                    "end": 657
                  },
                  "operator": "+",
                  "right": {
                    "type": "CallExpression",
                    "callee": {
                      "type": "Identifier",
                      "decorators": [],
                      "name": "sab",
                      "optional": false,
                      "typeAnnotation": null,
                      "start": 660,
                      "end": 663
                    },
                    "typeArguments": null,
                    "arguments": [],
                    "optional": false,
                    "start": 660,
                    "end": 665
                  },
                  "start": 654,
                  "end": 665
                },
                "operator": "+",
                "right": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "sba",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 668,
                  "end": 671
                },
                "start": 654,
                "end": 671
              },
              "operator": "+",
              "right": {
                "type": "CallExpression",
                "callee": {
                  "type": "Identifier",
                  "decorators": [],
                  "name": "sbb",
                  "optional": false,
                  "typeAnnotation": null,
                  "start": 674,
                  "end": 677
                },
                "typeArguments": null,
                "arguments": [],
                "optional": false,
                "start": 674,
                "end": 679
              },
              "start": 654,
              "end": 679
            },
            "definite": false,
            "start": 649,
            "end": 679
          }
        ],
        "declare": false,
        "start": 643,
        "end": 680
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 636,
      "end": 680
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 681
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 9,
    "end": 19
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 20,
    "end": 22
  },
  {
    "type": "Identifier",
    "value": "e5",
    "start": 23,
    "end": 25
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 26,
    "end": 27
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 28,
    "end": 32
  },
  {
    "type": "String",
    "value": "\"./hub-cancels\"",
    "start": 33,
    "end": 48
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 48,
    "end": 49
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 50,
    "end": 56
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 57,
    "end": 58
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 59,
    "end": 64
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 65,
    "end": 67
  },
  {
    "type": "Identifier",
    "value": "ca",
    "start": 68,
    "end": 70
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 70,
    "end": 71
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 72,
    "end": 77
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 78,
    "end": 80
  },
  {
    "type": "Identifier",
    "value": "cg",
    "start": 81,
    "end": 83
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 84,
    "end": 85
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 86,
    "end": 90
  },
  {
    "type": "String",
    "value": "\"./cancelled-a\"",
    "start": 91,
    "end": 106
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 106,
    "end": 107
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 108,
    "end": 114
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 115,
    "end": 116
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 117,
    "end": 122
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 123,
    "end": 125
  },
  {
    "type": "Identifier",
    "value": "cba",
    "start": 126,
    "end": 129
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 129,
    "end": 130
  },
  {
    "type": "Identifier",
    "value": "Gamma",
    "start": 131,
    "end": 136
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 137,
    "end": 139
  },
  {
    "type": "Identifier",
    "value": "cbg",
    "start": 140,
    "end": 143
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 144,
    "end": 145
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 146,
    "end": 150
  },
  {
    "type": "String",
    "value": "\"./cancelled-b\"",
    "start": 151,
    "end": 166
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 166,
    "end": 167
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 168,
    "end": 174
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 175,
    "end": 176
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 177,
    "end": 187
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 188,
    "end": 190
  },
  {
    "type": "Identifier",
    "value": "tw",
    "start": 191,
    "end": 193
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 193,
    "end": 194
  },
  {
    "type": "Identifier",
    "value": "Delta",
    "start": 195,
    "end": 200
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 201,
    "end": 203
  },
  {
    "type": "Identifier",
    "value": "TwDelta",
    "start": 204,
    "end": 211
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 212,
    "end": 213
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 214,
    "end": 218
  },
  {
    "type": "String",
    "value": "\"./type-wrapper\"",
    "start": 219,
    "end": 235
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 235,
    "end": 236
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 237,
    "end": 243
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 244,
    "end": 245
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 246,
    "end": 256
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 257,
    "end": 259
  },
  {
    "type": "Identifier",
    "value": "dv",
    "start": 260,
    "end": 262
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 263,
    "end": 264
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 265,
    "end": 269
  },
  {
    "type": "String",
    "value": "\"./diamond\"",
    "start": 270,
    "end": 281
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 281,
    "end": 282
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 283,
    "end": 289
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 290,
    "end": 291
  },
  {
    "type": "Identifier",
    "value": "deepValue",
    "start": 292,
    "end": 301
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 302,
    "end": 304
  },
  {
    "type": "Identifier",
    "value": "dm",
    "start": 305,
    "end": 307
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 307,
    "end": 308
  },
  {
    "type": "Identifier",
    "value": "omega",
    "start": 309,
    "end": 314
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 315,
    "end": 317
  },
  {
    "type": "Identifier",
    "value": "dmo",
    "start": 318,
    "end": 321
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 322,
    "end": 323
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 324,
    "end": 328
  },
  {
    "type": "String",
    "value": "\"./diamond-mid\"",
    "start": 329,
    "end": 344
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 344,
    "end": 345
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 346,
    "end": 352
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 353,
    "end": 354
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 355,
    "end": 360
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 361,
    "end": 363
  },
  {
    "type": "Identifier",
    "value": "saa",
    "start": 364,
    "end": 367
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 367,
    "end": 368
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 369,
    "end": 373
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 374,
    "end": 376
  },
  {
    "type": "Identifier",
    "value": "sab",
    "start": 377,
    "end": 380
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 381,
    "end": 382
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 383,
    "end": 387
  },
  {
    "type": "String",
    "value": "\"./sibling-after\"",
    "start": 388,
    "end": 405
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 405,
    "end": 406
  },
  {
    "type": "Keyword",
    "value": "import",
    "start": 407,
    "end": 413
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 414,
    "end": 415
  },
  {
    "type": "Identifier",
    "value": "alpha",
    "start": 416,
    "end": 421
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 422,
    "end": 424
  },
  {
    "type": "Identifier",
    "value": "sba",
    "start": 425,
    "end": 428
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 428,
    "end": 429
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 430,
    "end": 434
  },
  {
    "type": "Identifier",
    "value": "as",
    "start": 435,
    "end": 437
  },
  {
    "type": "Identifier",
    "value": "sbb",
    "start": 438,
    "end": 441
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 442,
    "end": 443
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 444,
    "end": 448
  },
  {
    "type": "String",
    "value": "\"./sibling-before\"",
    "start": 449,
    "end": 467
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 467,
    "end": 468
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 469,
    "end": 475
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 476,
    "end": 481
  },
  {
    "type": "Identifier",
    "value": "v5",
    "start": 482,
    "end": 484
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 485,
    "end": 486
  },
  {
    "type": "Identifier",
    "value": "e5",
    "start": 487,
    "end": 489
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 490,
    "end": 491
  },
  {
    "type": "Identifier",
    "value": "ca",
    "start": 492,
    "end": 494
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 495,
    "end": 496
  },
  {
    "type": "Identifier",
    "value": "cba",
    "start": 497,
    "end": 500
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 501,
    "end": 502
  },
  {
    "type": "Identifier",
    "value": "dv",
    "start": 503,
    "end": 505
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 505,
    "end": 506
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 507,
    "end": 513
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 514,
    "end": 519
  },
  {
    "type": "Identifier",
    "value": "g5",
    "start": 520,
    "end": 522
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 523,
    "end": 524
  },
  {
    "type": "Punctuator",
    "value": "[",
    "start": 525,
    "end": 526
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 526,
    "end": 529
  },
  {
    "type": "Identifier",
    "value": "cg",
    "start": 530,
    "end": 532
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 532,
    "end": 533
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 533,
    "end": 534
  },
  {
    "type": "Punctuator",
    "value": ",",
    "start": 534,
    "end": 535
  },
  {
    "type": "Keyword",
    "value": "new",
    "start": 536,
    "end": 539
  },
  {
    "type": "Identifier",
    "value": "cbg",
    "start": 540,
    "end": 543
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 543,
    "end": 544
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 544,
    "end": 545
  },
  {
    "type": "Punctuator",
    "value": "]",
    "start": 545,
    "end": 546
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 546,
    "end": 547
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 548,
    "end": 554
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 555,
    "end": 560
  },
  {
    "type": "Identifier",
    "value": "t5",
    "start": 561,
    "end": 563
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 564,
    "end": 565
  },
  {
    "type": "Identifier",
    "value": "tw",
    "start": 566,
    "end": 568
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 568,
    "end": 569
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 570,
    "end": 576
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 577,
    "end": 582
  },
  {
    "type": "Identifier",
    "value": "td5",
    "start": 583,
    "end": 586
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 586,
    "end": 587
  },
  {
    "type": "Identifier",
    "value": "TwDelta",
    "start": 588,
    "end": 595
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 596,
    "end": 597
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 598,
    "end": 599
  },
  {
    "type": "Identifier",
    "value": "d",
    "start": 600,
    "end": 601
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 601,
    "end": 602
  },
  {
    "type": "Numeric",
    "value": "5",
    "start": 603,
    "end": 604
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 605,
    "end": 606
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 606,
    "end": 607
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 608,
    "end": 614
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 615,
    "end": 620
  },
  {
    "type": "Identifier",
    "value": "m5",
    "start": 621,
    "end": 623
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 624,
    "end": 625
  },
  {
    "type": "Identifier",
    "value": "dm",
    "start": 626,
    "end": 628
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 629,
    "end": 630
  },
  {
    "type": "Identifier",
    "value": "dmo",
    "start": 631,
    "end": 634
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 634,
    "end": 635
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 636,
    "end": 642
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 643,
    "end": 648
  },
  {
    "type": "Identifier",
    "value": "s5",
    "start": 649,
    "end": 651
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 652,
    "end": 653
  },
  {
    "type": "Identifier",
    "value": "saa",
    "start": 654,
    "end": 657
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 658,
    "end": 659
  },
  {
    "type": "Identifier",
    "value": "sab",
    "start": 660,
    "end": 663
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 663,
    "end": 664
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 664,
    "end": 665
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 666,
    "end": 667
  },
  {
    "type": "Identifier",
    "value": "sba",
    "start": 668,
    "end": 671
  },
  {
    "type": "Punctuator",
    "value": "+",
    "start": 672,
    "end": 673
  },
  {
    "type": "Identifier",
    "value": "sbb",
    "start": 674,
    "end": 677
  },
  {
    "type": "Punctuator",
    "value": "(",
    "start": 677,
    "end": 678
  },
  {
    "type": "Punctuator",
    "value": ")",
    "start": 678,
    "end": 679
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 679,
    "end": 680
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./values",
        "raw": "\"./values\"",
        "start": 19,
        "end": 29
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 30
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./extra",
        "raw": "\"./extra\"",
        "start": 45,
        "end": 54
      },
      "attributes": [],
      "exportKind": "value",
      "start": 31,
      "end": 55
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 56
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./values\"",
    "start": 19,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 29,
    "end": 30
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 31,
    "end": 37
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 38,
    "end": 39
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 40,
    "end": 44
  },
  {
    "type": "String",
    "value": "\"./extra\"",
    "start": 45,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 54,
    "end": 55
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./values2",
        "raw": "\"./values2\"",
        "start": 19,
        "end": 30
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 31
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 32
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./values2\"",
    "start": 19,
    "end": 30
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 30,
    "end": 31
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 14,
        "end": 21
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 22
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
              "name": "own1",
              "optional": false,
              "typeAnnotation": null,
              "start": 36,
              "end": 40
            },
            "init": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 43,
              "end": 44
            },
            "definite": false,
            "start": 36,
            "end": 44
          }
        ],
        "declare": false,
        "start": 30,
        "end": 45
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 23,
      "end": 45
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 46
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 14,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 21,
    "end": 22
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 23,
    "end": 29
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 30,
    "end": 35
  },
  {
    "type": "Identifier",
    "value": "own1",
    "start": 36,
    "end": 40
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 41,
    "end": 42
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 43,
    "end": 44
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 44,
    "end": 45
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 14,
        "end": 21
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 22
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./other",
        "raw": "\"./other\"",
        "start": 37,
        "end": 46
      },
      "attributes": [],
      "exportKind": "value",
      "start": 23,
      "end": 47
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 48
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 14,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 21,
    "end": 22
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 23,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 30,
    "end": 31
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 32,
    "end": 36
  },
  {
    "type": "String",
    "value": "\"./other\"",
    "start": 37,
    "end": 46
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 46,
    "end": 47
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 14,
        "end": 21
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 22
    },
    {
      "type": "ExportNamedDeclaration",
      "declaration": null,
      "specifiers": [
        {
          "type": "ExportSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 32,
            "end": 36
          },
          "exported": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 32,
            "end": 36
          },
          "exportKind": "value",
          "start": 32,
          "end": 36
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./values",
        "raw": "\"./values\"",
        "start": 44,
        "end": 54
      },
      "exportKind": "value",
      "attributes": [],
      "start": 23,
      "end": 55
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 56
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 14,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 21,
    "end": 22
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 23,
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
    "value": "beta",
    "start": 32,
    "end": 36
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 37,
    "end": 38
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 39,
    "end": 43
  },
  {
    "type": "String",
    "value": "\"./values\"",
    "start": 44,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 54,
    "end": 55
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 14,
        "end": 21
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 22
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub2",
        "raw": "\"./hub2\"",
        "start": 37,
        "end": 45
      },
      "attributes": [],
      "exportKind": "value",
      "start": 23,
      "end": 46
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 47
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 14,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 21,
    "end": 22
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 23,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 30,
    "end": 31
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 32,
    "end": 36
  },
  {
    "type": "String",
    "value": "\"./hub2\"",
    "start": 37,
    "end": 45
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 45,
    "end": 46
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./values2",
        "raw": "\"./values2\"",
        "start": 19,
        "end": 30
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 31
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./importer2",
        "raw": "\"./importer2\"",
        "start": 46,
        "end": 59
      },
      "attributes": [],
      "exportKind": "value",
      "start": 32,
      "end": 60
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./values2",
        "raw": "\"./values2\"",
        "start": 75,
        "end": 86
      },
      "attributes": [],
      "exportKind": "value",
      "start": 61,
      "end": 87
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 88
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./values2\"",
    "start": 19,
    "end": 30
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 30,
    "end": 31
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 32,
    "end": 38
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 39,
    "end": 40
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 41,
    "end": 45
  },
  {
    "type": "String",
    "value": "\"./importer2\"",
    "start": 46,
    "end": 59
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 59,
    "end": 60
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 61,
    "end": 67
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 68,
    "end": 69
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 70,
    "end": 74
  },
  {
    "type": "String",
    "value": "\"./values2\"",
    "start": 75,
    "end": 86
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 86,
    "end": 87
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./re-a",
        "raw": "\"./re-a\"",
        "start": 19,
        "end": 27
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 28
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./re-b",
        "raw": "\"./re-b\"",
        "start": 48,
        "end": 56
      },
      "attributes": [],
      "exportKind": "type",
      "start": 29,
      "end": 57
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 58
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./re-a\"",
    "start": 19,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 27,
    "end": 28
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 29,
    "end": 35
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 36,
    "end": 40
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 41,
    "end": 42
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 43,
    "end": 47
  },
  {
    "type": "String",
    "value": "\"./re-b\"",
    "start": 48,
    "end": 56
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 56,
    "end": 57
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./dup",
        "raw": "\"./dup\"",
        "start": 14,
        "end": 21
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 22
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./re-a",
        "raw": "\"./re-a\"",
        "start": 42,
        "end": 50
      },
      "attributes": [],
      "exportKind": "type",
      "start": 23,
      "end": 51
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 52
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./dup\"",
    "start": 14,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 21,
    "end": 22
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 23,
    "end": 29
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 30,
    "end": 34
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 35,
    "end": 36
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 37,
    "end": 41
  },
  {
    "type": "String",
    "value": "\"./re-a\"",
    "start": 42,
    "end": 50
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 50,
    "end": 51
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./cyc-b",
        "raw": "\"./cyc-b\"",
        "start": 14,
        "end": 23
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 24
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
              "name": "fromA",
              "optional": false,
              "typeAnnotation": null,
              "start": 38,
              "end": 43
            },
            "init": {
              "type": "Literal",
              "value": 1,
              "raw": "1",
              "start": 46,
              "end": 47
            },
            "definite": false,
            "start": 38,
            "end": 47
          }
        ],
        "declare": false,
        "start": 32,
        "end": 48
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 25,
      "end": 48
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 49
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./cyc-b\"",
    "start": 14,
    "end": 23
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 23,
    "end": 24
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 25,
    "end": 31
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 32,
    "end": 37
  },
  {
    "type": "Identifier",
    "value": "fromA",
    "start": 38,
    "end": 43
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 44,
    "end": 45
  },
  {
    "type": "Numeric",
    "value": "1",
    "start": 46,
    "end": 47
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 47,
    "end": 48
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./cyc-a",
        "raw": "\"./cyc-a\"",
        "start": 19,
        "end": 28
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 29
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
              "name": "fromB",
              "optional": false,
              "typeAnnotation": null,
              "start": 43,
              "end": 48
            },
            "init": {
              "type": "Literal",
              "value": 2,
              "raw": "2",
              "start": 51,
              "end": 52
            },
            "definite": false,
            "start": 43,
            "end": 52
          }
        ],
        "declare": false,
        "start": 37,
        "end": 53
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 30,
      "end": 53
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 54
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./cyc-a\"",
    "start": 19,
    "end": 28
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 28,
    "end": 29
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 30,
    "end": 36
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 37,
    "end": 42
  },
  {
    "type": "Identifier",
    "value": "fromB",
    "start": 43,
    "end": 48
  },
  {
    "type": "Punctuator",
    "value": "=",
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
    "value": ";",
    "start": 52,
    "end": 53
  }
]
```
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
        "name": "legacy",
        "optional": false,
        "typeAnnotation": null,
        "start": 18,
        "end": 24
      },
      "body": {
        "type": "TSModuleBlock",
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
                  "name": "legacyValue",
                  "optional": false,
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSNumberKeyword",
                      "start": 48,
                      "end": 54
                    },
                    "start": 46,
                    "end": 54
                  },
                  "start": 35,
                  "end": 54
                },
                "init": null,
                "definite": false,
                "start": 35,
                "end": 54
              }
            ],
            "declare": false,
            "start": 29,
            "end": 55
          },
          {
            "type": "TSInterfaceDeclaration",
            "id": {
              "type": "Identifier",
              "decorators": [],
              "name": "LegacyOptions",
              "optional": false,
              "typeAnnotation": null,
              "start": 68,
              "end": 81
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
                    "name": "on",
                    "optional": false,
                    "typeAnnotation": null,
                    "start": 88,
                    "end": 90
                  },
                  "typeAnnotation": {
                    "type": "TSTypeAnnotation",
                    "typeAnnotation": {
                      "type": "TSBooleanKeyword",
                      "start": 92,
                      "end": 99
                    },
                    "start": 90,
                    "end": 99
                  },
                  "accessibility": null,
                  "static": false,
                  "start": 88,
                  "end": 100
                }
              ],
              "start": 82,
              "end": 104
            },
            "declare": false,
            "start": 58,
            "end": 104
          }
        ],
        "start": 25,
        "end": 106
      },
      "kind": "namespace",
      "declare": true,
      "global": false,
      "start": 0,
      "end": 106
    },
    {
      "type": "TSExportAssignment",
      "expression": {
        "type": "Identifier",
        "decorators": [],
        "name": "legacy",
        "optional": false,
        "typeAnnotation": null,
        "start": 116,
        "end": 122
      },
      "start": 107,
      "end": 123
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 124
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
    "type": "Identifier",
    "value": "namespace",
    "start": 8,
    "end": 17
  },
  {
    "type": "Identifier",
    "value": "legacy",
    "start": 18,
    "end": 24
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 25,
    "end": 26
  },
  {
    "type": "Keyword",
    "value": "const",
    "start": 29,
    "end": 34
  },
  {
    "type": "Identifier",
    "value": "legacyValue",
    "start": 35,
    "end": 46
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 46,
    "end": 47
  },
  {
    "type": "Identifier",
    "value": "number",
    "start": 48,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 54,
    "end": 55
  },
  {
    "type": "Keyword",
    "value": "interface",
    "start": 58,
    "end": 67
  },
  {
    "type": "Identifier",
    "value": "LegacyOptions",
    "start": 68,
    "end": 81
  },
  {
    "type": "Punctuator",
    "value": "{",
    "start": 82,
    "end": 83
  },
  {
    "type": "Identifier",
    "value": "on",
    "start": 88,
    "end": 90
  },
  {
    "type": "Punctuator",
    "value": ":",
    "start": 90,
    "end": 91
  },
  {
    "type": "Identifier",
    "value": "boolean",
    "start": 92,
    "end": 99
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 99,
    "end": 100
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 103,
    "end": 104
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 105,
    "end": 106
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 107,
    "end": 113
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 114,
    "end": 115
  },
  {
    "type": "Identifier",
    "value": "legacy",
    "start": 116,
    "end": 122
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 122,
    "end": 123
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./legacy",
        "raw": "\"./legacy\"",
        "start": 19,
        "end": 29
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 30
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./extra",
        "raw": "\"./extra\"",
        "start": 45,
        "end": 54
      },
      "attributes": [],
      "exportKind": "value",
      "start": 31,
      "end": 55
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 56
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./legacy\"",
    "start": 19,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 29,
    "end": 30
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 31,
    "end": 37
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 38,
    "end": 39
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 40,
    "end": 44
  },
  {
    "type": "String",
    "value": "\"./extra\"",
    "start": 45,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 54,
    "end": 55
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportNamedDeclaration",
      "declaration": null,
      "specifiers": [
        {
          "type": "ExportSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 19
          },
          "exported": {
            "type": "Identifier",
            "decorators": [],
            "name": "extraValue",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 19
          },
          "exportKind": "value",
          "start": 9,
          "end": 19
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./extra",
        "raw": "\"./extra\"",
        "start": 27,
        "end": 36
      },
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 37
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 38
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "extraValue",
    "start": 9,
    "end": 19
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 20,
    "end": 21
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 22,
    "end": 26
  },
  {
    "type": "String",
    "value": "\"./extra\"",
    "start": 27,
    "end": 36
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 36,
    "end": 37
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./re-extra",
        "raw": "\"./re-extra\"",
        "start": 19,
        "end": 31
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 32
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 47,
        "end": 54
      },
      "attributes": [],
      "exportKind": "value",
      "start": 33,
      "end": 55
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 56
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./re-extra\"",
    "start": 19,
    "end": 31
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 31,
    "end": 32
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 33,
    "end": 39
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 40,
    "end": 41
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 42,
    "end": 46
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 47,
    "end": 54
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 54,
    "end": 55
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./values",
        "raw": "\"./values\"",
        "start": 19,
        "end": 29
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 30
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./values",
        "raw": "\"./values\"",
        "start": 45,
        "end": 55
      },
      "attributes": [],
      "exportKind": "value",
      "start": 31,
      "end": 56
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 57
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./values\"",
    "start": 19,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 29,
    "end": 30
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 31,
    "end": 37
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 38,
    "end": 39
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 40,
    "end": 44
  },
  {
    "type": "String",
    "value": "\"./values\"",
    "start": 45,
    "end": 55
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 55,
    "end": 56
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./cancelled",
        "raw": "\"./cancelled\"",
        "start": 14,
        "end": 27
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 28
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./re-b",
        "raw": "\"./re-b\"",
        "start": 48,
        "end": 56
      },
      "attributes": [],
      "exportKind": "type",
      "start": 29,
      "end": 57
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 58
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./cancelled\"",
    "start": 14,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 27,
    "end": 28
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 29,
    "end": 35
  },
  {
    "type": "Identifier",
    "value": "type",
    "start": 36,
    "end": 40
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 41,
    "end": 42
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 43,
    "end": 47
  },
  {
    "type": "String",
    "value": "\"./re-b\"",
    "start": 48,
    "end": 56
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 56,
    "end": 57
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./re-a",
        "raw": "\"./re-a\"",
        "start": 19,
        "end": 27
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 28
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./cancelled",
        "raw": "\"./cancelled\"",
        "start": 43,
        "end": 56
      },
      "attributes": [],
      "exportKind": "value",
      "start": 29,
      "end": 57
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 58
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./re-a\"",
    "start": 19,
    "end": 27
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 27,
    "end": 28
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 29,
    "end": 35
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 36,
    "end": 37
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 38,
    "end": 42
  },
  {
    "type": "String",
    "value": "\"./cancelled\"",
    "start": 43,
    "end": 56
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 56,
    "end": 57
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 19,
        "end": 26
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 27
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 28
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 19,
    "end": 26
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 26,
    "end": 27
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./extra",
        "raw": "\"./extra\"",
        "start": 19,
        "end": 28
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 29
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 44,
        "end": 51
      },
      "attributes": [],
      "exportKind": "value",
      "start": 30,
      "end": 52
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 53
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./extra\"",
    "start": 19,
    "end": 28
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 28,
    "end": 29
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 30,
    "end": 36
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 37,
    "end": 38
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 39,
    "end": 43
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 44,
    "end": 51
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 51,
    "end": 52
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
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
              "name": "deepValue",
              "optional": false,
              "typeAnnotation": null,
              "start": 13,
              "end": 22
            },
            "init": {
              "type": "Literal",
              "value": 6,
              "raw": "6",
              "start": 25,
              "end": 26
            },
            "definite": false,
            "start": 13,
            "end": 26
          }
        ],
        "declare": false,
        "start": 7,
        "end": 27
      },
      "specifiers": [],
      "source": null,
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 27
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 28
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
    "value": "const",
    "start": 7,
    "end": 12
  },
  {
    "type": "Identifier",
    "value": "deepValue",
    "start": 13,
    "end": 22
  },
  {
    "type": "Punctuator",
    "value": "=",
    "start": 23,
    "end": 24
  },
  {
    "type": "Numeric",
    "value": "6",
    "start": 25,
    "end": 26
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 26,
    "end": 27
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./deep",
        "raw": "\"./deep\"",
        "start": 14,
        "end": 22
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 23
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 24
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./deep\"",
    "start": 14,
    "end": 22
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 22,
    "end": 23
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./values2",
        "raw": "\"./values2\"",
        "start": 19,
        "end": 30
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 31
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./mid",
        "raw": "\"./mid\"",
        "start": 46,
        "end": 53
      },
      "attributes": [],
      "exportKind": "value",
      "start": 32,
      "end": 54
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 55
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./values2\"",
    "start": 19,
    "end": 30
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 30,
    "end": 31
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 32,
    "end": 38
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 39,
    "end": 40
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 41,
    "end": 45
  },
  {
    "type": "String",
    "value": "\"./mid\"",
    "start": 46,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 53,
    "end": 54
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./mid",
        "raw": "\"./mid\"",
        "start": 19,
        "end": 26
      },
      "attributes": [],
      "exportKind": "type",
      "start": 0,
      "end": 27
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub-mid",
        "raw": "\"./hub-mid\"",
        "start": 42,
        "end": 53
      },
      "attributes": [],
      "exportKind": "value",
      "start": 28,
      "end": 54
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 55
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
    "type": "Identifier",
    "value": "type",
    "start": 7,
    "end": 11
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 12,
    "end": 13
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 14,
    "end": 18
  },
  {
    "type": "String",
    "value": "\"./mid\"",
    "start": 19,
    "end": 26
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 26,
    "end": 27
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 28,
    "end": 34
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 35,
    "end": 36
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 37,
    "end": 41
  },
  {
    "type": "String",
    "value": "\"./hub-mid\"",
    "start": 42,
    "end": 53
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 53,
    "end": 54
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportNamedDeclaration",
      "declaration": null,
      "specifiers": [
        {
          "type": "ExportSpecifier",
          "local": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 13
          },
          "exported": {
            "type": "Identifier",
            "decorators": [],
            "name": "beta",
            "optional": false,
            "typeAnnotation": null,
            "start": 9,
            "end": 13
          },
          "exportKind": "value",
          "start": 9,
          "end": 13
        }
      ],
      "source": {
        "type": "Literal",
        "value": "./values",
        "raw": "\"./values\"",
        "start": 21,
        "end": 31
      },
      "exportKind": "value",
      "attributes": [],
      "start": 0,
      "end": 32
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 33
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
    "type": "Punctuator",
    "value": "{",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "beta",
    "start": 9,
    "end": 13
  },
  {
    "type": "Punctuator",
    "value": "}",
    "start": 14,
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
    "value": "\"./values\"",
    "start": 21,
    "end": 31
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 31,
    "end": 32
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./re-beta",
        "raw": "\"./re-beta\"",
        "start": 14,
        "end": 25
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 26
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 27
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./re-beta\"",
    "start": 14,
    "end": 25
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 25,
    "end": 26
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 14,
        "end": 21
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 22
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./beta-barrel",
        "raw": "\"./beta-barrel\"",
        "start": 37,
        "end": 52
      },
      "attributes": [],
      "exportKind": "value",
      "start": 23,
      "end": 53
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 54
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 14,
    "end": 21
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 21,
    "end": 22
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 23,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 30,
    "end": 31
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 32,
    "end": 36
  },
  {
    "type": "String",
    "value": "\"./beta-barrel\"",
    "start": 37,
    "end": 52
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 52,
    "end": 53
  }
]
```
__ESTREE_TEST__:AST:
```json
{
  "type": "Program",
  "body": [
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./beta-barrel",
        "raw": "\"./beta-barrel\"",
        "start": 14,
        "end": 29
      },
      "attributes": [],
      "exportKind": "value",
      "start": 0,
      "end": 30
    },
    {
      "type": "ExportAllDeclaration",
      "exported": null,
      "source": {
        "type": "Literal",
        "value": "./hub",
        "raw": "\"./hub\"",
        "start": 45,
        "end": 52
      },
      "attributes": [],
      "exportKind": "value",
      "start": 31,
      "end": 53
    }
  ],
  "sourceType": "module",
  "hashbang": null,
  "start": 0,
  "end": 53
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
    "type": "Punctuator",
    "value": "*",
    "start": 7,
    "end": 8
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 9,
    "end": 13
  },
  {
    "type": "String",
    "value": "\"./beta-barrel\"",
    "start": 14,
    "end": 29
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 29,
    "end": 30
  },
  {
    "type": "Keyword",
    "value": "export",
    "start": 31,
    "end": 37
  },
  {
    "type": "Punctuator",
    "value": "*",
    "start": 38,
    "end": 39
  },
  {
    "type": "Identifier",
    "value": "from",
    "start": 40,
    "end": 44
  },
  {
    "type": "String",
    "value": "\"./hub\"",
    "start": 45,
    "end": 52
  },
  {
    "type": "Punctuator",
    "value": ";",
    "start": 52,
    "end": 53
  }
]
```
