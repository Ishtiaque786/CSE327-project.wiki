# Coding Standards: (PHP) 

 

## Naming Conventions:
***
 

Use lowercase letters in a variable, action/filter, and function names. Separate words via underscores. 

    Example: function some_name( $some_variable ) {[...]} 

Class names should use capitalized words separated by underscores. 

    Example: class Walker_Category extends Walker {[...]} 

Constants should be in all upper-case with underscores separating words: 

    Example: define ('DOING_AJAX', true); 

Files should be named descriptively using lowercase letters. Hyphens should separate words. 

    Example: my-plugin-name.php 
## Single and Double Quotes:

Use single and double quotes when appropriate. If we are not evaluating anything in the string, we use single quotes. 

    Example: echo '<a href="/static/link" title="Yeah yeah!">Link name</a>'; 

 

## Indentation: 

Our indentation should always reflect logical structure. Use real tabs and not spaces, as this allows the most flexibility across clients. 

    [tab]$foo   = 'somevalue'; 

    [tab]$foo2  = 'somevalue2'; 

    [tab]$foo34  = 'somevalue3'; 

 

 

## Brace Style: 

Braces shall be used for all blocks in the style shown here: 

 

 

    if (condition) { 

             action1(); 

             action2(); 

      } elseif (condition2 && condition3) { 

             action3(); 

             action4(); 

      } else { 

           defaultaction(); 

       } 

 

## Use elseif, not else if: 

else if is not compatible with the colon syntax for if/else blocks. For this reason, use elseif for conditionals. 

 

## Declaring Arrays: 

Using long array syntax (array(1, 2, 3)) for declaring arrays is generally more readable than short array syntax ( [1, 2, 3]), particularly for those with vision difficulties. Additionally, it’s much more descriptive for beginners. 

Arrays must be declared using long array syntax. 

 

## Opening and Closing PHP Tags: 

When embedding multi-line PHP snippets within an HTML block, the PHP open and close tags must be on a line by themselves. 

     function foo() { 

           ?> 

              <div> 

              <?php 

              echo bar( 

                     $baz, 

                     $bat 

            ); 

            ?> 

             </div> 

       <?php 

}  
 

 
***
