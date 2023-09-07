Voir aussi [[Shell]], [[Administration unix]], [[ksh]], [[sh]].


## Introduction
* +++ http://www.bash.academy/
* recettes https://github.com/dylanaraps/pure-bash-bible
* Belle manpage http://man.cx/bash%281%29
* Gros rappel syntaxe : https://docs.google.com/spreadsheet/ccc?key=0AtLHgwXYff3zdDk3a3ZUdHRIWnNzbWl0S1hxQ0NHWXc#gid=0
* http://codex.wordpress.org/UNIX_Shell_Skills
* http://wiki.bash-hackers.org/scripting/basics
* http://www.injunea.demon.co.uk/pages/page208.htm
* bonne faq http://mywiki.wooledge.org/BashFAQ
  * http://mywiki.wooledge.org/BashFAQ/105


## Sécurité
Voir les examples de bash-coding-style ci-après
* http://www.davidpashley.com/articles/writing-robust-shell-scripts.html


## installation
* +++ http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html


## Conventions
* https://github.com/icy/bash-coding-style
* https://github.com/ralish/bash-script-template

### perso
Notamment :
* do_nothing=1
* $return_value
* tee
* ...


## Utilisation

### tests
* double bracket is best https://tldp.org/LDP/abs/html/testconstructs.html#DBLBRACKETS

* string `[[ -z "$STRING" ]]` https://tldp.org/LDP/abs/html/comparison-ops.html
  * Always quote a tested string
  * `-z` string is **null**, that is, has zero length
  * `-n` string is **not null**
* file system `[[ -p /dev/fd/0 ]]` https://tldp.org/LDP/abs/html/fto.html
  * `-f` file is a regular file (not a directory or device file)
  * `-s` file is not zero size
  * `-d` file is a directory
  * `-b` file is a block device
  * `-c` file is a character device
  * `-p` file is a [pipe](https://tldp.org/LDP/abs/html/special-chars.html#PIPEREF)
  * `-h` `-L` file is a [symbolic link](https://tldp.org/LDP/abs/html/basic.html#SYMLINKREF)
  * `-S` file is a [socket](https://tldp.org/LDP/abs/html/devref1.html#SOCKETREF)
  * `-t` file ([descriptor](https://tldp.org/LDP/abs/html/io-redirection.html#FDREF)) is associated with a terminal device
  * `-r` file has read permission (for the user running the test)
  * `-w` file has write permission (for the user running the test)
  * `-x` file has execute permission (for the user running the test)
  * `-g` set-group-id (sgid) flag set on file or directory
  * `-k` sticky bit set
  * `-O` you are owner of file
  * `-G` group-id of file same as yours
  * `-N` file modified since it was last read
  * `f1 -nt f2` file f1 is newer than f2
  * `f1 -ot f2` file f1 is older than f2
  * `f1 -ef f2` files f1 and f2 are hard links to the same file
  * DEPRECATED
    * `-e` file exists (deprecated and use is discouraged)
    * `-a` file exists (deprecated and use is discouraged)


### chaînes de caractères
* http://linuxtopia.org/online_books/advanced_bash_scripting_guide/string-manipulation.html
* http://stackoverflow.com/questions/2264428/converting-string-to-lower-case-in-bash-shell-scripting

### listes et tableaux
Usage variable suivant les variantes ([[sh]], [[ksh]]...). Un tableau se crée explicitement par déclaration ou automatiquement avec l'[[IFS]] :
```bash
TODO
```

#### Test présence dans une liste
```bash
export LISTE_CONFIG_DS="CFG_TKY_SA|CFG_J_1|CFG_EOM|CFG_EOY|CFG_VARHIST|CFG_CCT|CFG_VAR|CFG_NR_INT|CFG_NR_PROD|CFG_VAR2|CFG_EOM1|CFG_EOM2|CFG_EOM3|CFG_J  _1_BIS|CFG_J_1_INT|CFG_FOS|CFG_TEST|CFG_EOD|CFG_FS|CFG_RW|CFG_SVAR|CFG_LINUX|CFG_CCC_TEST|CFG_ON|CFG_PREPROD|CFG_DEF|CFG_LD|CFG_HISTO"

if [[ $1 = @($LISTE_CONFIG_DS) ]]; then
   ...
```


## Constantes

```bash
$0 = argv[0]
$1 $2 ...
$*
$?

$HOSTNAME
$HOSTTYPE
```

```bash
$BASH_SUBSHELL
${BASH_SOURCE[$i+1]}
${BASH_LINENO[$i]}
${FUNCNAME[$i]}

OSL_debug "hello from `basename "$BASH_SOURCE"`"
OSL_debug "[$FUNCNAME($*)]"  <-- nom de la fonction courante
`dirname "$BASH_SOURCE"`
```


## Entrées / sorties / redirections

### opérateurs
* http://www.tuteurs.ens.fr/unix/shell/entreesortie.html, extrait :
```bash
La panoplie complète des redirections est la suivante :
>  : change la sortie standard de la commande pour la placer dans un fichier.
<  : change l'entrée standard de la commande pour la prendre dans un fichier.
|  : branche la sortie standard de la commande de gauche sur l'entrée standard de la commande de droite.
>> : change la sortie standard pour l'ajouter à la fin d'un fichier existant.
|| : exécuter la commande suivante si la première a échoué.
&& : n'exécuter la commande suivante que si la première a réussi.
```
* référence complète très détaillée : http://abs.traduc.org/abs-5.0-fr/ch19.html
* et aussi http://tldp.org/LDP/abs/html/ops.html

### sorties usuelles
Les commandes sortent par défaut vers *stdout*. Autres choix :
* vers rien : *> /dev/null*
* vers *stderr* : *> /dev/stderr*
* vers un fichier : *> fichier.txt*
* stderr vers stdout : *2>&1*

### redirections inter flux
?

### écrire plusieurs lignes dans un fichier
D'abord rediriger en "écrasement ***>***" puis en "addition ***>>***" :
```bash
echo "Hello." > $HOME_DEV_ENV/ReadMe.txt
echo "It is recommended that you DON'T CHANGE OR ADD anything in this folder." >> $HOME_DEV_ENV/ReadMe.txt
```


## Analyse de chaîne

### couper une chaîne en mots
Si le séparateur est constitué des caractères d'espacement, on peut utiliser la chaîne comme des paramètres avec awk :
```bash
echo "I       src/system/dep" | awk '{print $2}'
--> src/system/dep
```

### chercher quelque chose dans la sortie d'une commande

#### Méthode 1 : Utiliser tout simplement grep
```bash
local test=`svn info $1 2>&1 | grep "not a working copy"`
if [[ -d $1 && -z $test ]]; then
   return 1
else
   return 0
fi
```

#### Méthode 2 : analyse ligne par ligne
Plus complexe mais plus fin, nécessite une redéfinition de [[IFS]].

Lecture ligne par ligne : http://www.cyberciti.biz/faq/ksh-read-file/  +  http://www.unix.com/shell-programming-scripting/42602-how-do-i-iterate-thru-each-line-file-shell-scripting.html

```bash
TODO exemple
```



## Techniques classiques

### en-tête de script
http://stackoverflow.com/a/19622569/587407

```bash
#!/usr/bin/env bash
## Supposedly run on a properly installed agent, see:
## https://confluence.dashlane.com/display/WP/Bamboo+continuous+integration+-+ci
set -u -e -o pipefail
trap exit ERR
```

### se placer dans un dossier standard
```bash
pushd `dirname $0`/.. > /dev/null
…
popd > /dev/null
```

### paramètres
https://dev.to/rpalo/handling-arguments-in-bash-scripts-3o5m
```bash
if [[ "$1" = "-h" | $# -gt 1 |]]; then # num of args > 2 or -h
   usage # will exit
fi
```

```bash
function usage {
  echo "`basename $0` -e <environment> "
  echo "  -s, --stage <stage>             the shipit stage to deploy to"
  echo "  -b, --branch <banch>            the branch to deploy (default master)"
  echo "  --rollingDeploy <0|1>           should we remove environment servers from the farm ?"
  echo "  --skipSearchSync <0|1>          should we skip search sync process ? (default 0: no)"
  echo "  --skipDatabaseMigration <0|1>   should we skip database migration process ? (default 0: no)"
}

while [[ $# > 0 ]]; do
  case "$1" in
    -s|--stage)
      DEPLOY_STAGE="$2"
      shift
    ;;

    --rollingDeploy)
      ROLLING_DEPLOY="$2"
      shift
    ;;

   (...)

   -h|--help)
     usage
     exit 0
   ;;

    *) # Unknown option
     ;;
  esac
  shift || (usage && exit 1)
done

[ -z "$DEPLOY_STAGE" ] && (echo "ERROR: No shipit stage specified" && exit 1)
[ -z "$BRANCH" ] && BRANCH="master"
[ -z "$ROLLING_DEPLOY" ] && ROLLING_DEPLOY="1"
(…)
```

### boucler sur des lignes

#### depuis la sortie d'une commande
```bash
output=`svn status -u $TARGET_LOCAL_DIR`

# to split lines along \n, we must change the IFS
OIFS="$IFS" # backup Internal Field Separator
IFS='
' # this makes IFS a newline
for line in $output; do
   echo $line
   ...
done
```

#### depuis le contenu d'un fichier
```bash
while read line ## REM : source file given at the end
do
   #print ">>> $line"
done <"$path_list_file"
```

#### parsing avancé avec ignorage des ligne blanches et des commentaires
```bash
ACTION_DO_NOTHING=0

local action=$ACTION_DO_NOTHING # by default

while read line ## REM : source file given at the end
do
	print ">>> $line"
	if [[ ${#line} == 0 ]]; then
		CVM_debug "blank line"
		action=$ACTION_DO_NOTHING
	elif [[ $line =~ ^[#]+* ]]; then
		# if line begins with a #, it's a comment and should be ignored
		CVM_debug "comment"
		action=$ACTION_DO_NOTHING
	else
		## line should be further parsed
		OSL_OUTPUT_abort_execution_because_not_implemented
	fi

	# now act
	if [[ $action != $ACTION_DO_NOTHING ]]; then
		OSL_OUTPUT_abort_execution_because_not_implemented
	fi
done < "$compfile_path"
```

### switch/case
```bash
case $REPLY in
p | P)
   echo "You chose to proceed."
   ;;
a | A)
   echo "You chose to abort."
   ;;
* )
   echo "I don't understand, I abort."
   ;;
esac
```

### fichiers temporaires
```bash
mktemp
```
http://www.cyberciti.biz/tips/shell-scripting-bash-how-to-create-temporary-random-file-name.html

et même encore mieux :
```bash
TMPFILE=$(mktemp /tmp/gitodo.XXXXXX)
trap 'rm -f $TMPFILE' EXIT
```
https://github.com/kayladnls/gitodo/blob/master/gitodo

### Afficher à la fois dans stdout et dans un fichier
Utiliser l'outil [[tee]]. Voir la page dédiée.

### Appeler un autre script ou une commande

#### simple
Trop souvent oublié, on rappelle que pour lancer une commande depuis un script shell, *il suffit de la taper telle quelle* ;-)
```bash
echo "Hello world"
ls -la
```
Si besoin, on récupère le code de retour ***immédiatement*** après en lisant la variable $?
```bash
cmret=$? # store the return value of the previous command
```
***Attention*** cette variable change vite de valeur, il est donc conseillé de stocker son contenu dans une autre variable immédiatement après le lancement de la commande.

Enfin, si on veut également récupérer la sortie :
```bash
output=`cat $script | sed s!\#current_migration_id\#!"${migration_id}"!g`
let cmret=$? # store the return value of the previous command

# check return value (currently always true...)

# TODO process the output to detect errors
if [ $cmret != 0 ]; then
   migration_ok=0
else
   migration_ok=1
fi
```

#### avec un pipe
http://aplawrence.com/Blog/B955.html
```bash
. $0 $* 2>&1 | tee -a $LOGFILE
return_code=$PIPESTATUS
```
Attention **[[bash]]** uniquement !

### lister des fichiers

#### version simple
```bash
echo "* Looking for ddl scripts..."
ksh_scripts_raw=`ls -A -1 --color=never *.ksh`

# loop over the result
IFS='
'
for ddl_script in $ksh_scripts_raw; do
   echo "$ddl_script"
done

# restore IFS
IFS=$ORIGINAL_IFS
```
explication de la commande [[ls]] utilisée :
```bash

# -A = all except . and .. (-a includes them)

# -1     list one file per line
ls -A -1 --color=never
```

ou encore plus direct :
```bash
for f in $(ls -A -1 -d $SRC_FOLDER/$line 2>/dev/null); do
   ...
done
```

#### version complexe
```bash

# specially crafted command for maximum and convenient infos

# stored in a special member var

# -l = listing mode (one line per file)

# -A = all except . and .. (-a includes them)

# --time-style=\"+time\" = will print "time" instead

#                          of the useless and hard to parse modification date
STANDARD_LS_CMD = "ls -al --color=never --time-style=\"+time\" \"%s\""

# \d+ = number

# \s+ = any spaces

# .* = anything
LS_LINE_MATCHING_REG = re.compile('^\d+\s+(\w+)\s+(\w+)\s+(\d+)\s+time\s+(.*)')
LS_SYMLINK_MATCHING_REG = re.compile('(.*) -> (.*)')
```

### rechercher des fichiers
```bash
echo "looking for .rc files..."
rc_files_raw=`find -L . \( -name "*.rc" \) -type f -print`

# loop over the result
IFS='
'
for rc_file in $rc_files_raw; do
   echo "- found $rc_file"
done
```



## Divers

### Comparaison des différents shells
* http://www.faqs.org/faqs/unix-faq/shell/shell-differences/
* ...



### Savoir quel est le shell actuel
http://unix.stackexchange.com/questions/9501/how-to-test-what-shell-i-am-using-in-a-terminal
```bash
ps -p$$ -ocmd=""
```

### manipulation de path
```bash
basename $0
dirname $0                    <-- chemin relatif du sossier contenant
readlink -f "$0"              <-- donne un chemin absolu
readlink -f $( dirname $0 )   <-- chemin absolu du dossier contenant
```
(http://andy.wordpress.com/2008/05/09/bash-equivalent-for-php-realpath/)

### Calculs de temps
Timing d'execution :
```bash


# We want to detect failure.

# We can't get an error code,

# but we can infer failure by timing the execution
seconds_before=`date +%s`    # elapsed seconds since 1970

# call to ...
...

# attempt to detect failure
seconds_after=`date +%s`
duration=`expr $seconds_after - $seconds_before`

#echo "duration = ($seconds_after - $seconds_before) = $duration" # debug
if [[ $duration -lt 30 ]]; then # 30s min
	echo ""
	echo "XXX Processing failure (took to few time) XXX"
	echo ""
	exit -1
fi
```

âge d'un fichier :
```bash

seconds=`date +%s`    # elapsed seconds since 1970
seconds_of_checkfile=`date -r $SVN_EXEC_ENV_CHECKFILE +%s` # same for the file

age=`expr $seconds - $seconds_of_checkfile`

#echo "age of check file = ($seconds - $seconds_of_checkfile) = $age" # debug

if [[ $age -gt 60 ]]; then
	echo "File is too old (error 2/$age)" > /dev/stderr
	# return value stays to error
else
	# OK
	RETURN_VALUE=1
fi
```

### Manipulations binaires
```bash

# we use xxd to convert to and back from hexadecimel

# cf. http://unix.stackexchange.com/questions/10826/shell-how-to-read-the-bytes-of-a-binary-file-and-print-as-hexadecimal

# convert binary file to textual hexa
xxd -ps "$file" > "$file.before.hex"

# direct editing of the hexadecimal representation
cat "$file.before.hex" | sed s!..5552492f2f!$target!g > "$file.after.hex"

#convert back to binary
xxd -ps -revert "$file.after.hex" > "$file"
```

### variables construites
http://stackoverflow.com/questions/6543149/how-to-construct-variable-name-in-bash

### auto-incréments
seulement sur bash récent

```bash
echo {1..9}
mkdir -p toto/{2012..2018}/0{1..9}/0{1..9}
mkdir -p toto/{2012..2018}/0{1..9}/{10..31}
mkdir -p toto/{2012..2018}/{10..12}/0{1..9}
mkdir -p toto/{2012..2018}/{10..12}/{10..31}
```

## Avancé
* http://stackoverflow.com/questions/78497/design-patterns-or-best-practices-for-shell-scripts
* http://stackoverflow.com/questions/185451/quick-and-dirty-way-to-ensure-only-one-instance-of-a-shell-script-is-running-at

### redéfinir le prompt
?


## sous Windows
* http://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/
* http://www.howtogeek.com/265900/everything-you-can-do-with-windows-10s-new-bash-shell/
* http://www.nextinpact.com/news/99572-bash-ubuntu-sous-windows-10-comment-installer.htm

## problèmes rencontrés

### bad array subscript
Vu avec présence de >*, que sh n'a pas l'air d'aimer...

## where does this command comes from?
`type` or `which` https://unix.stackexchange.com/questions/85249/why-not-use-which-what-to-use-then


## à lire / à trier
* http://spencertipping.com/posts/2013.0814.bash-is-irrecoverably-broken.html
* http://cfajohnson.com/shell/articles/dynamically-loadable/
* http://www.tldp.org/LDP/abs/html/abs-guide.html
* http://stackoverflow.com/questions/4638874/how-to-loop-through-a-directory-recursively
* http://serverfault.com/questions/72476/clean-way-to-write-complex-multi-line-string-to-a-variable
* http://stackoverflow.com/questions/496702/can-a-shell-script-set-environment-variables-of-the-calling-shell/497479#497479
* http://crashingdaily.wordpress.com/2008/03/07/clearing-environment-variables-in-bash-scripts/