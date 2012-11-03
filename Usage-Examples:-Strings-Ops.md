These usage examples focus on producing strings and parsing strings into variables. 
 
# String substitutions

String substitutions are essential, must have easy way to put data into 
file names, command lines args, etc to be given to OS commands. The string type provide a % (__mod) operation which
using a "dictionary" table would allow to express the following: 

    mycmdStr = 'your_batch.exe /n {CONFIG} /m {USERNAME}' % {CONFIG=configName, USERNAME=yourName}

A shorter form, but have to count args so not as clear

    mycmdStr = 'your_batch.exe /n {1} /m {2}' % {configName, yourName}

Shorter still, but reader must count # args:

    mycmd = 'your_batch.exe /n {} /m {}' % {configName, yourName}

The modulo operator works with os.EnvVar, fs.Path and strings; can't use > or < because used for string comparison

    list1 = {'{1}\\a\\b', '{2}\\a\\c', '{1}\\b\\d', '{2}\\a\\b'} % Values (a,b,c)
    list2 = {'{DIR1}\\a\\b', '{DIR2}\\a\\c', '{DIR1}\\b\\d', '{DIR2}\\a\\b'}
                    % Dict {DIR1='..', DIR2=os.env.SOME_ENV_VAR}

In general: 

    var = string % string => string
    var = string % table (array or map) => string
    var = string % List => string
    var = string % Dict => string
    var = table % string => table
    var = table % List => table
    var = table % Dict => table

# Pattern input

Inverse operation of formatted output is pattern input like string.capture():

    a, b = string.capture(destPath, '(%a)\\(%a)')

or shorter:

    a, b = destPath:capture('(%a)\\(%a)')

The regexp equivalent would be, if such library exists for Lua and is imported:

    a, b = destPath:capturex('([:alpha:])\\([:alpha:])')
