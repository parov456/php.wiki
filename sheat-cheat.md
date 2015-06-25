`isset($var)`-> test si une variable existe -> renvoit true
`unset($var)`-> test destruit une variable -> renvoit false
`empty($var)`-> test si une variable est vide

`gettytype("chaine de carectère")`-> connaite le type de données
`is_string()("chaine de carectère")`

`$maPhrase = "Mon prénom est Christophe." ;`

// Vous pouvez facilement manipuler des chaînes en utilisant les fonctions intégrées.
// $maPhrase est la chaine de caractère d'origine
// 11 est la position du premier caractère du verbe
// 3 est la longueur (le nombre de caractères) du verbe de cette phrase
`$verbe = substr($maPhrase, 11, 3); `
`print $verbe;`
// affiche "est"



`strpos(string, "a")`-> renvoie true si la lettre à été trouvé, renovie la position de la lettre dans la string
`round(M_PI,3);`-> arrondi à 3 deciaml un nombre
`array_push`-> ajoute un élément à un tableau