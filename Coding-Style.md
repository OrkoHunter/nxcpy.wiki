For writing code in C language, we follow Linux Kernel's coding convention : https://www.kernel.org/doc/Documentation/CodingStyle

Even if you don't follow, give it a read. It's entertaining.

### Summary
* Indentation
 * Tabs are 8 characters
 * Use Tabs for indentation _not_ characters
 * Better use switch cases
 * Break multiple statements into different lines
* Long lines
 * Limit on the length of lines is 80 columns
 * Readability Counts, so sometimes it may exceed
* Braces
 * Don't add an almost empty new line for initializing curly braces
 * Don't add braces for a single line statement
  * Doesn't apply where if only one branch of the conditional statement. Use braces then.
* Spaces
 * Use a space after keywords `if`, `switch`, `case`, `for`, `do`, `while`
 * But not after `sizeof`, `typeof`, `alignof`, `__attribute__`
  * This is _bad_ `s = sizeof( struct file );`
 * `*` must be adjacent to the data or function name not to the type name.

   ```C
       char *linux_banner;
       unsigned long long memparse(char *ptr, char **retptr);
       char *match_strdup(substring_t *s);
   ```
 * Use one space around (on each side of) most binary and ternary operators, such as any of these:

	`=`, `+`, `-`, `<`, `>`, `*`, `/`, `%`, `|`, `&`, `^`, `<=`, `>=`, `==`, `!=`, `?`, `:`
 * but no space after unary operators:

	`&`, `*`, `+`, `-`, `~`, `!`, `sizeof`, `typeof`, `alignof`, `__attribute__`, `defined`

	`++`, `--`, `->`, `.`
 * Do not leave trailing whitespace! _Beware of smart editors_

* Naming
 * Use of camel Case is frowned upon. Use underscore separated function names.
 * `tmp` and `i` _should_ be used at there obvious places.

* Typedefs
 * ...umm, Never use them

* Functions
 * No. of local variables should not exceed 5-10
 * Use `goto`s and do centralization of functions

* Comments
 * Explain _WHAT_ not _HOW_. Avoid over commenting
 * Avoid commenting inside a function. Comment on top with _WHAT_ and _WHY_
 * `/*` is preferred, not the C99 style `//`
 
* Macros
 * Capitalized
 * Function resembling macros can be in small case
 * Macros with multiple statements should be enclosed in a do - while block
 * Use `\` to continue macro definition across several lines
