Exercice 1.
===========
Dans le projet [003-jsf](https://github.com/marc-bouvier-dav/dav-jee-tuto/tree/master/003-jsf), créer un template permettant
 - d'importer automatiquement la feuille de style `style.css`
 - de personnaliser le titre de l'entête (`<title>`) avec une valeur par défaut si la page ne surcharge pas cette valeur
 - de personnaliser le titre principal de la page (`<h1>`) avec la même valeur que le titre de l'entête
 - d'ajouter le lien retour en bas de la page

Appliquer ce template aux pages d'exemple suivantes : 
 - /webapp/exemple1.xhtml
 - /webapp/exemple2.xhtml
 - /webapp/composants/**
 - /webapp/convert/**

Correction
----------

/templates/template-exo1.xhtml

```
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:h="http://java.sun.com/jsf/html"
      xmlns:ui="http://java.sun.com/jsf/facelets">
    <h:head>
        <title><ui:insert name="title">Titre par défaut</ui:insert></title>
        <h:outputStylesheet  name="style.css" library="css" />
    </h:head>
    <h:body>
        <h1><ui:insert name="title">Titre par défaut</ui:insert></h1>
        <ui:insert name="content"></ui:insert>
        <p><h:link value="Retour" outcome="index" /></p>
    </h:body>
</html>
```
Facelet avant utilisation du template
-------------------------------------

```
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
xmlns:h="http://java.sun.com/jsf/html"
xmlns:dav="http://xmlns.jcp.org/jsf/composite/dav">
    <h:head>
        <title>Facelet</title>
        <h:outputStylesheet  name="style.css" library="css" />
    </h:head>
    <h:body>
        <h1>Facelet simple</h1>
        <p>Cette facelet ne contient qu'un texte simple</p>
        <dav:exemple value="#{codeExemples.faceletSimple}"/>
        <p>
            <h:link value="Retour" outcome="index"/>
        </p>
    </h:body>
</html>
```


Facelet après utilisation du template
-------------------------------------

Il n'est plus nécessaire d'ajouter le style, le lien de retour et le titre de l'entête est le même que le titre de la page.
Pour créer une nouvelle page sur le même modèle il suffit d'utiliser le template, et de redéfinir les inclusions "title" et "content".

```
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
xmlns:ui="http://java.sun.com/jsf/facelets"
xmlns:dav="http://xmlns.jcp.org/jsf/composite/dav">
    <ui:composition template="/templates/template-exo1.xhtml">
    <ui:define name="title">Facelet simple</ui:define>
    <ui:define name="content">
        <p>Cette facelet ne contient qu'un texte simple</p>
        <dav:exemple value="#{codeExemples.faceletSimple}"/>
    </ui:define>
    </ui:composition>
</html>
``` 
