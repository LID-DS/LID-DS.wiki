# CVE-2019-5418

## victim:

   ruby Docker image rails app from  https://github.com/mpgn/CVE-2019-5418/tree/master/demo
   contains vulnerable ApplicationController at ip:3000/chybeta 

## normal:

    visit random site

## exploit:

    exploits ApplicationController through header manipulation and extracts /etc/passwd

# CVE-2018-3760

## victim:

    Docker image from vulhub rails app with basic CRUD possibilities
    contains vulnerable sprockets implementation

## normal:

    executes random surfing and CRUD on victim

## exploit:

    exploits sprockets vulnerability CVE-2018-3760 and extracts /etc/passwd
