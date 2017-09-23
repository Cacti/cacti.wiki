# Development Standards

Over the years Cacti has had attempt to adhere to standards in code construction, syntax, style, etc. It has been a very organic grow which has resulted in some mixed styles.  Cacti is in the process of moving to [PHP Standards Recommendations](http://www.php-fig.org/psr/) (PSR) standards.

Initially we are moving to [PSR-2](http://www.php-fig.org/psr/psr-2/) code syntax standard with the following exceptions:

* Initial white space must be tabs not spaces followed by the use of spaces to align elements after initial tab.
* In a block of variable assignments or array elements (moved to multi-line) it is acceptable, but not required, to use spaces to align the `=` or `=>` for the purpose of readability.
* Bracketing/braces should start on the same line of the statement.  For example: 
  * `if (expression) {`, 
  * `} else {`, 
  * and `} elseif {`
* Function declarations should include ending braces on the same line as the function.  For example: 
  * `function name($params ...) {`
* White-space inside of evaluations is discouraged.  For example: 
  * `if (expression) {` and not `if ( expression ) {`.
* Using single quotes to enclose strings, and arrays.  This save quite a bit of page processing time.  Use of double quotes is acceptable in certain circumstances.