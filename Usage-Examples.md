This page provides examples of shell scripting tasks done with bluash. The categories are broadly: 

* basics: use command line arguments given to script, call "sub procedures", branch on conditions
* combine character strings and numbers into other strings
* read and write environment variables
* loop over lists of files, extension types, folders, etc
* start and stop processes, capture and parse their output, send them input created in script, branch based on exit code of process
* various filesystem operations like copy or move files, list files in a folder, walk filesystem, find all files that satisfy some condition on filename or content, etc

# Basics

Basic functionality: 

    > require('bluash') -- lua-based shell environment

Will provide bluash.os, bluash.fs, bluash.io, etc. These can also be "merged" into global env: 

    > bluash.install_global()

Shell creates the 'script' struct, containing:

    script.args -- table of args given to script
    script.name -- arg[0] ie name of script
    script.workdir -- cwd for script
    script.path -- path to where script located
    script.stdout
    script.stdin
    script.stderr

No need for echo, use print() function instead.
To print tables use pprint; items on separate lines

    > pprint (123, 456, 789)
    1: 123
    2: 456
    3: 789

    > pprint {a=1, b=2, c=4}
    a: 1
    b: 2
    c: 4

and table (array) of tables (arrays) as a traditional table

    > tt = {
        {123, 'abc'}, 
        {456, 'def'}, 
        {789, 'ghi'},
        }
    > printFormat = {
        formats=('{-10}', '{=15}'), 
        headers=('header1', 'header2'), 
        index=true }
    > pprint (tt, printFormat)
       header1  header2
    1: 123        abc
    2: 456        def
    3: 789        ghi

Use Lua's builtin var assignment to get cmd line args:

    configName, yourName = unpack(script.args)

Premature exit has to use "return" for now (could create an exit() function via C extension?):

    if configName == nil then 
        error("missing args")
        return
    end

Procedures are straightforward: 

    function yourProcedure(a,b,c)
       blabla
       return answer
    end

Doing help(something) will look for the __doc member of something and print it, if it exists. 

    help(os)       -- help on 'os': will print the different methods and commands
    help(os.dir)   -- help on 'dir' cmd: will print __doc if exists, otherwise output from "dir /?"
    help(yourCmd)  -- help on 'yourCmd'; assumes on path, will output __doc if exists, otherwise "yourCmd /?" or "yourCmd /h"

Doing vars(something) will print the items of the table (same as old foreach(table, print)).

# Looping (Iteration)

Iterations are a pain in Windows command shells; not so in Lua. Find item in a table; 'Values' is a Lua class: 

    found = nil
    for ii in Values('debug', 'release', 'none') do
        if configName == ii then 
            found='hello'
            break 
        end
    end

'Values' could be a functor: an object with methods, and a 'call' method which returns iterator as above, 
thus allowing:

    > key = Values('debug', 'release', 'none'):find(configName)
    > print('Item was at index=' .. key)
    2

Another option; is this better? (but rather not have too many global functions)

    key = find(configName, {'debug', 'release', 'none'))

In many cases what we want is to do something on all items of a table that
satisfy some condition until some other condition occurs. Generically: 

    foreach(tableRef, itemAction, filter, untilCondition)

For instance 

    foreach({1,2,3,4,5,6,7,8,9}, print, 
        function (ii) return ii % 2 == 0 end, 
        function (ii) return ii < 7 end
        )
    
or

    Values(1,2,3,4,5,6,7,8,9):foreach(
        print, 
        function (ii) return ii % 2 == 0 end, 
        function (ii) return ii < 7 end
        )
    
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

# Environment Variables

Anything under os.env is automatically created via __newindex which 
returns os.EnvVar object:

    os.env.VAR1 = '..\\a\\b'
    os.env.VAR2 = 'seomthing'

will set VAR1 and VAR2 if they don't exist, otherwise will overwrite existing values. The type of 
os.env.SOMETHING is os.EnvVar. 

String concat with os.EnvVar works:

    os.env.PATH= SOME_DIR .. '\\aa\\bb;' .. SOME_DIR .. '\\aa\\cc'

Substitution too (will work with strings, ENV vars, commands, etc). The 
following converts os.EnvVar obj to string, creating new env var SOME_VAR: 
os.env.SOME_VAR = '{1} {2}' % {os.env.VAR1, SOME_DIR}

Environment variables can also be patterned: 

    var = os.env.SOME_VAR:split(';') -- split into list of items using ';' as separator
    var = os.env.SOME_VAR:split(' ') -- using space as separator
    a,b = os.env.SOME_VAR:capture('%a, %b') -- like string.capture

Could export some of the ones mentioned in http://windows7tips.com/environment-variables-windows-vista-7.html by default so vars(os.env) would show them. 

EnvVar can also be un/set with un/set(), particularly useful when setting to 
something that is not a string: set() knows how to convert it to string 

    os.env.PATH:set(path)
    os.env.SOME_DIR:unset() 

PATH manipulation; 

    path = os.env.PATH:split(';')
    print( type(path) ) -- prints 'Values'
    path:insert(yourPath)
    path:append(yourPath)
    path:prepend(yourPath)
    os.env.Path = path:join(';')


# Interact with filesystem

Use the fs object: 

    for ii in fs.dirs() do -- fs.dirs() defaults to cwd of current drive
        -- do something with ii
    end

    fs.setcwd('..')
    dDrive = fs.d
    dDrive:setcwd('..') -- does it on drive 'd:'; every drive available
    fs.d:goto() -- like "d:" at command line: switches to that drive
    fs.pushcwd()
    fs.setcwd(parentdir) -- pre-defined global
    fs.getcwd() -- shows cwd on current drive
    fs.popcwd() -- same as fs:setcwd( fs.dirstack:pop() )

    os.env.VMT_HOME = fs.getcwd()

A file is an object: 

    f = fs.File('somefile.txt', 'w')
    f:write('something')
    f:writeline('something')

    destdir = dir1 .. '\\' .. dir2 .. '\\' .. dir3 -- destdir is a plain string
    destdir = fs.Path(dir1, dir2, dir3) -- now an object representing dir1\dir2\dir3
    print(destdir) -- uses tostring()

Use fs:catpath(...) for file path manip: 

    fs:concat(targetdir, targetname .. targetext)

# OS commands

OS shell commands are in the os table; it has predefined commands:

    print( os:isCmd('dir') ) -- prints true
    print( os.dir )    -- prints 'function: ....'
    print( os.getcwd ) -- prints 'function: ....'

Note that interrogating the OS directly uses methods, to distinguish from 
'properties' such as executables which are table entries

If it doesn't know the command, it will assume it is an executable
so it will create an entry in 'os' table:

    print( os:isCmd('yourCmd') ) -- prints false
    yourCmd = os.yourCmd 
    print( yourCmd ) -- prints 'function: ....'

Such "sweetener" is not always desirable, so it can be turned off:

    os:setNewCmdOnDemand(false)


Commmands are objects: os.Cmd. It can be anything that can be run by a shell; 

    yb = os.Cmd ('your_batch.exe /n debug') -- 

This defines a command but does not execute it. The above will eventually run correctly if your_batch is on PATH and working dir is CWD. Otherwise, easiest is to switch to table call: 

    yb = os.Cmd {'your_batch.exe /n debug', path='/some/path', workDir='/some/other/path'}

Use a method call to run, ignoring any stdout/err output: 

    yb:run() 

This blocks till run() returns; output goes to stdout, stderr too but prefixed with marker. Can run again: 

    yb:run() 

Note that os:run(...) is short for os.Cmd(...):run()

Common need is command line args easy to create from script data; this will use 

    out, err = os:run(yb)

The return is the stdout and stderr of the process once it has exited

    print('stdout: ' .. out)
    print('stderr: ' .. err)

Now for command line args via string substitutions:

    mycmd2 = os.Cmd {'your_batch.exe /n {CONFIG} /m {USERNAME}', path='/a/b/c', workDir='/d/e/f'}
    os:run(mycmd2, {CONFIG=something, USERNAME=somethingElse})

or should it be 

    os:run {mycmd2, CONFIG=something, USERNAME=somethingElse}

Also have a "start": run, background, return:

    os:start('vmt_cpp.sln') -- will open Visual Studio if installed

Parametric commands: 

    xcopy2 = os.xcopy('{file1} {file2} /D/Y/{exec}')

Then to run it: 
 
    xcopy2 {file1='file1.txt', file2='file2.log'} :run()

or 

    os:run {xcopy2, file1='file1.txt', file2='file2.log'}

# Piping

Pipe command output to stdout: 

    os.dir() > stdout

This implicitely means "run the command". Piping can involve any object that takes 
an os:IOStruct as input and returns one as output:

    function ioStructProc(inStruct) return someNewStruct end
    xcopy3 > os.grep('/f') > ioStructProc > 'somefile.txt'
    
Indeed, piping an IOStruct to a string saves it to the file of that name. 

Can capture the output into local var for processing; must be of type os.IoStruct

    result = IoStruct()
    xcopy3 > result
    print(result)

An example uses a lot of what shown already: 

    function copyFiles(fsTreeRoot, extensions, destPath)
        extensions = extensions:split(' ')
        xcopy = os.Cmd('xcopy %3% %1% %2%' % {destPath, xcopyArgs}
        for dir in fs.walkTree(fsTreeRoot) do 
            for ext in items(extensions) do 
                files = fs.glob(dir, ext) -- array of fs.File objects
                xcopy:run(files) -- gives args to cmd stringno output
            end
        end
    end

    for ii in items(someVar) do
        folder, typeA, typeB, typeC = ii:capture('(%a),(%a),(%a),(%a)')
        copyFiles(fs.Path(folder, typeA), ".EXE .EXE.CONFIG .DLL", destPath)
        copyFiles(fs.Path(folder, typeB), ".EXE .EXE.CONFIG .DLL", destPath)
        copyFiles(fs.Path(folder, typeC), ".EXE .EXE.CONFIG .DLL", destPath)
    end

Will the following work? 

    os.help 
        > function (ios)
            ...do stuff...
            return newIos
          end
        > os.more


