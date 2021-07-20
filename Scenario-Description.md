# CVE-2018-3760

## victim:

    Docker image from vulhub.
    Rails app with basic CRUD possibilities.
    Contains vulnerable sprockets implementation.

## normal:

    Executes random surfing and CRUD on victim.

## exploit:

    Exploits sprockets vulnerability CVE-2018-3760 and extracts /etc/passwd.
