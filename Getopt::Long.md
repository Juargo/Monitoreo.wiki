> `GetOptions("dir_check_multi|dcm:s" => \$dir_check_multi,`

>            `"warning|w:n"=>\$warning,`

>            `"critical|c:n"=>\$critical,`

>                         `"h|H|help" => \&_usage);`

[ManualPerl](http://perldoc.perl.org/Getopt/Long.html#Mixing-command-line-option-with-other-arguments)

Tipos de datos:
* :s - String
* :n - numerico

Se puede pasar funciones como variable
 "h|H|help" => \&_usage);

