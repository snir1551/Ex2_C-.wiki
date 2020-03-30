the phoneticFinder.cpp file that executes the functions

1. are_words_equal: 
                  get four variables(text of the user, search word of the user, start index, end index)
                  and return boolean(true or false)
                  The function looks for a sub-word in the text and checks if there is a match with the 
                  map replacement
                  if the function found match so return: true, else return: false

2. find: 
       get two variables(text of the user, the word of the use) return string
       The function searches all text subtitles and checks for a match (use the are_words_equal)
       If found match between sub-text to the word of the user return true
       if not found match between sub-text to the word of the user return invalid_argument(exception)
       and if the user try to find emepty word return invalid_argument(exception)
         
       