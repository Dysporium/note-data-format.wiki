# NDF Formal Grammar Specification

This document provides a formal grammar specification for the Note Data Format (NDF) using Extended Backus-Naur Form (EBNF).

## Character Set

NDF uses UTF-8 encoding. The grammar is defined in terms of Unicode code points.

## Terminal Symbols

```
WHITESPACE     = ? Unicode whitespace characters (U+0020, U+0009, etc.) ? ;
NEWLINE        = ? U+000A (LF) or U+000D U+000A (CRLF) ? ;
DIGIT          = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
LETTER         = ? Unicode letter characters ? ;
ALPHANUMERIC   = LETTER | DIGIT ;
UNDERSCORE     = "_" ;
HYPHEN         = "-" ;
DOT            = "." ;
COLON          = ":" ;
COMMA          = "," ;
SEMICOLON      = ";" ;
HASH           = "#" ;
QUOTE          = '"' | "'" ;
BACKSLASH      = "\" ;
EQUALS         = "=" ;
PLUS           = "+" ;
MINUS          = "-" ;
ASTERISK       = "*" ;
SLASH          = "/" ;
PERCENT        = "%" ;
EXCLAMATION    = "!" ;
QUESTION       = "?" ;
AT             = "@" ;
DOLLAR         = "$" ;
PIPE           = "|" ;
LBRACE         = "{" ;
RBRACE         = "}" ;
LBRACKET       = "[" ;
RBRACKET       = "]" ;
LPAREN         = "(" ;
RPAREN         = ")" ;
```

## Grammar Rules

### Document Structure

```
document       = { line } ;
line           = ( key_value_pair | comment | empty_line ) NEWLINE ;
empty_line     = { WHITESPACE } ;
comment        = { WHITESPACE } HASH { any_char_except_newline } ;
```

### Key-Value Pairs

```
key_value_pair = indent key COLON [ value ] ;
indent         = { WHITESPACE } ;
key            = identifier | quoted_string ;
```

### Identifiers

```
identifier     = ( LETTER | UNDERSCORE ) { LETTER | DIGIT | UNDERSCORE | HYPHEN | DOT } ;
```

### Values

```
value          = simple_value 
               | inline_object 
               | inline_array 
               | multiline_string 
               | nested_object 
               | nested_array 
               | reference 
               | type_hint_value ;
```

### Simple Values

```
simple_value   = unquoted_string 
               | quoted_string 
               | number 
               | boolean 
               | null_value ;
```

### Strings

```
unquoted_string = { any_char_except_special } ;
quoted_string   = ( DQUOTE { escaped_char | any_char_except_quote } DQUOTE )
                | ( SQUOTE { escaped_char | any_char_except_squote } SQUOTE ) ;
escaped_char    = BACKSLASH ( "n" | "t" | "r" | BACKSLASH | QUOTE | ":" | "," ) ;
DQUOTE          = '"' ;
SQUOTE          = "'" ;
```

**Special characters that require quoting:**
- `:` (colon)
- `,` (comma)
- `#` (hash)
- `[` `]` (brackets)
- `{` `}` (braces)
- `"` `'` (quotes)
- Leading/trailing whitespace
- Reserved keywords: `yes`, `no`, `true`, `false`, `null`, `none`, `-`
- Leading `$` or `@` (unless part of reference/type hint)

### Numbers

```
number         = [ MINUS ] integer [ fraction ] [ exponent ] ;
integer        = DIGIT { DIGIT } ;
fraction       = DOT DIGIT { DIGIT } ;
exponent       = ( "e" | "E" ) [ PLUS | MINUS ] DIGIT { DIGIT } ;
```

### Booleans

```
boolean        = "yes" | "no" | "true" | "false" ;
```

### Null Values

```
null_value     = "null" | "none" | "-" ;
```

### Inline Objects

```
inline_object  = LBRACE [ object_entry { COMMA object_entry } ] RBRACE ;
object_entry   = key COLON value ;
```

**Parsing rules:**
- Commas separate entries only at depth 0
- Nested braces/brackets are preserved
- Whitespace around colons and commas is optional

### Inline Arrays

```
inline_array   = LBRACKET [ array_item { COMMA array_item } ] RBRACKET ;
array_item     = value ;
```

**Parsing rules:**
- Commas separate items only at depth 0
- Nested brackets/braces are preserved
- Whitespace around commas is optional

### Multiline Strings

```
multiline_string = COLON PIPE NEWLINE { indented_line } ;
indented_line    = indent content NEWLINE ;
content          = { any_char_except_newline } ;
```

**Rules:**
- Content must be indented more than the key
- Empty lines are preserved
- Trailing empty lines are stripped
- Indentation is relative to the key's indent + 2 spaces

### Nested Objects

```
nested_object  = COLON NEWLINE { nested_key_value_pair } ;
nested_key_value_pair = indent key COLON [ value ] NEWLINE ;
```

**Indentation rules:**
- Nested content must be indented more than the parent key
- Standard indent increment is 2 spaces
- Indentation must be consistent (all spaces or all tabs, not mixed)

### Nested Arrays

```
nested_array   = COLON NEWLINE { array_item_line } ;
array_item_line = indent MINUS [ value ] NEWLINE ;
```

**Rules:**
- Array items start with `-` (hyphen)
- Items must be indented more than the parent key
- Empty items (just `-`) indicate nested structures

### References

```
reference_def  = DOLLAR identifier COLON value ;
reference_use  = DOLLAR identifier [ "/" path ] ;
path           = identifier { DOT identifier | LBRACKET ( integer | identifier ) RBRACKET } ;
```

**Rules:**
- References are defined with `$name: value`
- References are used with `$name` or `$name/path`
- References must be defined before use (unless `preserveReferences` is enabled)
- Reference names follow identifier rules

### Type Hints

```
type_hint_value = AT type_name [ type_params ] WHITESPACE value ;
type_name       = identifier ;
type_params     = LBRACKET integer RBRACKET ;
```

**Examples:**
- `@time 2024-01-15T10:30:00Z`
- `@embedding 0.1,0.2,0.3`
- `@f[128] 0.1,0.2,0.3`

**Rules:**
- Type hints are metadata and don't affect parsing
- The value after the type hint is parsed normally
- Type hints are preserved during round-trip if supported

### Space-Separated Lists

```
space_list     = simple_value { WHITESPACE simple_value } ;
```

**Rules:**
- Only applies when value doesn't start with quote
- Items must not contain dots
- Items must be short (< 20 characters)
- More than one item required
- Used as fallback when comma-separated parsing doesn't apply

### Comma-Separated Lists

```
comma_list     = simple_value { COMMA simple_value } ;
```

**Rules:**
- Only applies when value doesn't start with quote
- Commas separate items
- Whitespace around commas is trimmed
- Used for inline lists without brackets

## Precedence and Ambiguity Resolution

1. **Quoted strings** have highest precedence - they preserve all content
2. **Inline structures** (`{...}`, `[...]`) are parsed before simple values
3. **References** (`$name`) are recognized before unquoted strings
4. **Type hints** (`@type`) are recognized before values
5. **Comma-separated lists** are parsed before space-separated lists
6. **Space-separated lists** are only used when other patterns don't match

## Lexical Rules

1. **Whitespace**: Spaces and tabs are significant for indentation
2. **Comments**: `#` starts a comment that extends to end of line
3. **Inline comments**: Comments can appear after values: `key: value # comment`
4. **Trailing whitespace**: Warned but not error (unless strict mode)
5. **Empty lines**: Preserved in multiline strings, ignored elsewhere

## Error Conditions

The grammar defines the following error conditions:

1. **Invalid key**: Key cannot be empty
2. **Duplicate key**: Same key at same level (warning, last wins)
3. **Invalid indent**: Indent less than parent but not at block boundary
4. **Unclosed quote**: Quoted string not terminated
5. **Unclosed bracket**: `[` without matching `]`
6. **Unclosed brace**: `{` without matching `}`
7. **Invalid reference**: Reference used but not defined
8. **Invalid number**: Number format not recognized

## Examples

### Valid Documents

```
# Simple key-value
name: Alice
age: 30

# Nested object
user:
  name: Bob
  email: bob@example.com

# Array
tags: python, ai, ml

# Multiline
description: |
  This is a
  multi-line string
```

### Invalid Documents

```
# Missing colon
name Alice

# Invalid indent
user:
name: Bob  # Should be indented

# Unclosed quote
message: "Hello world

# Invalid reference
endpoint: $undefined_ref
```

## Implementation Notes

- The grammar is designed for single-pass parsing
- Indentation is tracked relative to parent context
- Comments are stripped during parsing (not preserved in AST)
- Round-trip preservation requires canonicalization rules (see CANONICALIZATION.md)

