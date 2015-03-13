*Documentation Technique*

Sommaire
<wiki:toc max_depth="5" />

#summary One-sentence summary of this page.

= Introduction =

= Authentification =
 * Par la page d'index
 * En paramètre get (getUser et getPass)

= Functions.php =

 == buildConnection ==
 * @param string $p_type
 * @param string $p_host
 * @param string $p_base
 * @param string $p_mdp
 * @return \PDO


 == buildSession == 
 * @param array $p_params
 * @return string


 == checkKey ==
 * @param boolean $p_modePublic


 == isDecode ==
 * @param array $p_userAgent
 * @return boolean


 == envoiMail ==
 * @param string $p_email_mail_ori
 * @param string $p_email_labelle_ori
 * @param string $p_email_mail_reply
 * @param string $p_email_labelle_reply
 * @param string $p_email_mails_dest
 * @param string $p_email_mails_copy
 * @param string $p_email_mails_cache
 * @param string $p_message_txt
 * @param string $p_message_html
 * @param string $p_sujet
 * @return string


 == equal ==
 * @global stdClass $bufferTest
 * @param type $param1
 * @param type $param2
 * @param type $message


 == exceptions_error_handler ==
 * @param type $severity
 * @param type $message
 * @param type $filename
 * @param type $lineno
 * @return type
 * @throws ErrorException


 == finishTransaction ==
 * @global type $idTransaction
 * @global type $connection
 * @global type $prefixTable
 * @param string $_strSorti


 == formatTypeData ==
 * @param array $p_datas
 * @param \stdClass $p_params
 * @return array


 == getBrowser ==
 * @return array


 == getDateTimeWithMili ==
 * @return string|\DateTime


 == getEnumValues ==
 * @param array $p_array
 * @param string $p_key
 * @return string


 == get_string_between ==
 * @param string $string
 * @param string $start
 * @param string $end
 * @return string


 == initTransaction ==
 * @return int


 == multiexplode ==
 * @param string $delimiters
 * @param string $string
 * @return array


 == outputCSV ==
 * @param string $data


 == recupGet ==
 * @param array $p_arrayIn
 * @param boolean $p_bolDecode
 * @return array


 == recupInput, changement de nom du recupGet. ==
 * @param array $p_arrayIn
 * @param boolean $p_bolDecode
 * @return array

 
 == test ==
 * @global stdClass $bufferTest
 * @param type $name
 * @param type $anonFunc
 * @return \stdClass


 == updateTransaction ==
 * @global type $idTransaction
 * @global type $connection
 * @global type $prefixTable
 * @param type $p_array


= Functions.js =


 == AJ ==
 * @returns {XMLHttpRequest}



 == addStat ==
 * @param {String} user
 * @param {String} page
 * @param {String} action



 == addUtilisateur ==
 * @param {String} p_nom
 * @param {String} p_prenom
 * @param {String} p_email
 * @param {String} p_motDePasse
 * @param {String} p_codeUtilisateur
 * @returns {Array}



 == afficheAideIhm ==
 * @param {String} p_user
 * @returns {String}



 == arrondir ==
 * @param {float|int} p_value
 * @param {int} p_precision
 * @returns {float|int}



 == buildParamsGetFromJson ==
 * @param {json} p_input
 * @returns {String}



 == cacherAide ==
 * @param {String} p_user



 == @name callBD ==
 * @desc Appel distant
 * @param {string} p_URLInterface
 * @param {string} p_type
 * @param {string} p_dataType
 * @param {json} p_tabInput
 * @param {string} p_functionRetour
 * @param {boolean} p_async
 * @returns {array}



 == changeCouleur ==
 * @param {Obj} ligne



 == changeOutline ==
 * @param {String} p_ligne
 * @param {String} p_borderStyle
 * @param {String} p_borderColor



 == checkAuth ==
 * @param {string} page
 * @returns {String}



 == checkAuthentification ==



 == checkMaintenance ==



 == @name convertSecondsToTime ==
 * @desc Seconds to hh:mm:ss
 * @param {int} p_second
 * @returns {String}



 == daysInMonth ==
 * 
 * @param {type} month
 * @param {type} year
 * @returns {@exp;dd@call;getDate}



 == del_Cookie ==
 * @param {string} p_name




 == deleteSQL ==
 * @param {String} p_sql
 * @returns {String|Array}



 == getAuth ==
 * @param {String} p_log
 * @param {String} p_pass
 * @returns {array|unresolved}



 == getAuthInfo ==
 * @param {String} p_code_user
 * @returns {array|unresolved}



 == getFloatToInt ==
 * 
 * @param {type} p_float
 * @returns {String}



 == getHtmlMenu ==
 * @param {type} p_rang
 * @returns {String}



 == @name getJour ==
 * @desc Converti le numéro du jour en son label
 * @param {String} p_valJour
 * @returns {String}



 == getListValeurPourAttribut ==
 * @param {json} p_obj
 * @param {string} p_attribut
 * @returns {Array}



 == getMilise ==
 * @returns {@exp;d@call;getTime}



 == getObjDateFromStrUs ==
 * @desc retourne l'object date pour un string date US
 * @param {type} p_strDate
 * @returns {Date}



 == getPageActivite ==
 * @returns {Array}



 == getParamGet ==
 * @param {String} name
 * @returns {String}



 == getParameter ==
 * @param {string} p_param_name
 * @returns { int|varchar }



 == getRecupUtilisateur ==
 * @param {String} p_nom
 * @param {String} p_prenom
 * @param {String} p_email
 * @param {String} p_codeUtilisateur
 * @returns {Array}



 == getRound ==
 * @param {Float} p_val
 * @param {Int} p_deci
 * @returns {Float}



 == getSQL ==
 * @param {String} p_sql
 * @returns {Array}



 == getStrDateFR ==
 * @returns {String}



 == getStrDateFrFromUs ==
 * @param {String} p_strDate
 * @returns {String}



 == getStrDateTime ==
 * @returns {String}



 == getStrDateTimeFrFromUs ==
 * @param {String} p_strDateTime
 * @returns {String}



 == getStrDateTimeUS ==
 * @returns {String}



 == @name getStrDateTimeUSLessSeparator ==
 * @desc Retour le date time 
 * @format au format YYYYMMDDHHMISS
 * @returns {String}



 == getStrDateUsFromFr ==
 * 
 * @param {type} p_strDate
 * @returns {String}



 == getTabMenu ==
 * @param {String} p_rang
 * @returns {Array}



 == getUserActivite ==
 * @returns {Array}



 == get_cookie ==
 * @param {string} p_name
 * @returns {String}



 == getter ==
 * @param {string} p_table
 * @param {string} p_get
 * @param {string} p_filtre
 * @returns {json}



 == initWorker ==
 * @desc pour initialiser un worker 
 * @param {string} p_fileWorker
 * @param {string} p_fonctionRetour
 * @returns {Worker}



 == init_commun == 



 == insertContact == 
 * @param {String} p_reponse
 * @param {String} p_message
 * @param {String} p_code_user
 * @returns {Array}



 == insertSQL == 
 * @param {String} p_sql
 * @returns {String|Array}



 == isDateSupported == 
 * Detecte si le format input date est supporter par le navigateur.
 * @returns {Boolean}



 == isInArray == 
 * @param {string} p_value
 * @param {array} p_array
 * @returns {Boolean}



 == isInt == 
 * @param {String} p_strValue
 * @returns {Int|String}



 == iterateAttributesAndFormHTMLLabels == 
 * Json to HTML UL/LI
 * @param {object} o
 * @returns {String}



 == log == 
 * @param {int} p_type
 * @param {string} p_msg



 == login == 
 * @param {string} p_log
 * @param {string} p_pass
 * @param {string} p_page
 * @returns {object}



 == logout == 



 == mainfunc == 
 * @param {Function} func




 == messagesBtOn == 



 == messagesLus == 



 == messagesShow == 



 == notification == 
 * Show notification
 * @param {string} p_div
 * @param {string} p_message
 * @param {string} p_nivo



 == Hidden notification == 
 * 
 * @param {type} p_div



 == objDataTableFromJsonArray == 
 * 
 * @param {object} p_JsonArray
 * @returns {object}



 == pad2 == 
 * @param {String} number
 * @returns {String}



 == remetCouleur == 
 * @param {object} ligne




 == saisirContact == 
 * 
 * @param {type} p_codeDate
 * @param {type} p_reponse
 * @param {type} p_message
 * @returns {undefined}



 == sendFile == 
 * @param {type} p_fichiers
 * @param {type} p_dossier
 * @param {type} p_nom



 == send_mail == 
 * @param {String} p_email_mail_ori
 * @param {String} p_email_labelle_ori
 * @param {String} p_email_mail_reply
 * @param {String} p_email_labelle_reply
 * @param {String} p_email_mails_dest
 * @param {String} p_email_mails_copy
 * @param {String} p_email_mails_cache
 * @param {String} p_message_txt
 * @param {String} p_message_html
 * @param {String} p_sujet
 * @returns {array|unresolved}



 == setEnvOda == 
 * Pour definir le context



 == setMontrer_aide_ihm == 
 * @param {String} p_user
 * @param {String} p_value
 * @returns {undefined}



 == setParameter == 
 * @param {String} p_param_name
 * @param {String} p_param_value
 * @returns {String}



 == set_cookie == 
 * @param {string} p_name
 * @param {string} p_value



 == setter == 
 * @param {string} p_table
 * @param {string} p_set
 * @param {string} p_filtre
 * @returns {json}



 == show_commun == 



 == Sleep == 
 * @param {int} milliseconds



 == strMinInHeureMin == 
 * @param {String} p_nbMinute
 * @returns {String}



 == terminateWorker == 
 * @desc pour finir le worker
 * @param {type} p_worker
 * @returns {undefined}



 == uploadFile ==
 * @param {type} p_id_input
 * @param {type} p_dossier
 * @param {type} p_nom



 == workerMessage ==
 * @desc Constructeur pour notre obj message
 * @param {string} cmd
 * @param {json} parameter
 * @returns {WorkerMessage}

= API REST =

== Spécification ==
 * TODO

= Build application =
 * http://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command-line%20Interface
 
 * Procédure de mise à jour
<pre>
npm install -g cordova
cd my_project
cordova platform update android
</pre>


== Signer et align ==
 * Build app
<pre>cordova build android --release</pre>

 * Signe 
<pre>
keytool -genkey -v -keystore "C:/DATAS/TASKS/Task 006 - Android/project/frontEndboni14app.keystore" -alias happykiller -keyalg RSA -keysize 2048 -validity 10000
</pre>
 
<pre> 
jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore "C:/DATAS/TASKS/Task 006 - Android/project/frontEnd/boni14app.keystore" -storepass hunter -keypass hunter "C:/DATAS/TASKS/Task 006 - Android/project/frontEnd/Boni14App-release-unsigned.apk" happykiller
</pre>

<pre> 
jarsigner -verify "C:/DATAS/TASKS/Task 006 - Android/project/frontEnd/Boni14App-release-unsigned.apk"
</pre>
 
 * ZIP align
<pre> 
zipalign -f -v 4 "C:/DATAS/TASKS/Task 006 - Android/project/frontEnd/Boni14App-release-unsigned.apk" "C:/DATAS/TASKS/Task 006 - Android/project/frontEnd/Boni14App-release.apk"
</pre>

<pre> 
zipalign -c -v 4 "C:/DATAS/TASKS/Task 006 - Android/project/frontEnd/Boni14App-release.apk"
</pre>

== Android Manifest ==
<pre>
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.VIBRATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.RECORD_VIDEO" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />
    <uses-permission android:name="android.permission.WRITE_CONTACTS" />
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
</pre>