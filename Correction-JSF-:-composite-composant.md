Exercice 1.
===========

Composant
---------

Composant 005-persitence/src/main/webapp/resources/dav/formationListe.xhtml

```
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:cc="http://xmlns.jcp.org/jsf/composite"
      xmlns:h="http://xmlns.jcp.org/jsf/html"
      xmlns:p="http://primefaces.org/ui">

    <!-- INTERFACE -->
    <cc:interface shortDescription="Ce composant permet d'afficher une liste de Formations">
        <cc:attribute name="rowSelectUpdate" type="java.lang.String"
                      shortDescription="Liste des composants à mettre à jour lors de la sélection d'une ligne de la liste de formations"/>
        <cc:attribute name="value" type="java.util.Collection" shortDescription="Collection de Formation sur laquelle le tableau est construit"/>
        <cc:attribute name="selection" type="fr.davidson.sample.jee.domain.model.formation.Formation" shortDescription="Valeur sélectionnée"/>
    </cc:interface>

    <!-- IMPLEMENTATION -->
    <cc:implementation>
        <!-- Exercice 1. : https://github.com/marc-bouvier-dav/dav-jee-tuto/wiki/JSF-:-composite-composant -->
        <h:form id="form-liste-formations">
            <p:dataTable value="#{cc.attrs.value}"
                         var="rowFormation"
                         rowKey="#{rowFormation.id}"
                         selectionMode="single"
                         selection="#{cc.attrs.selection}"
                         >
                <p:ajax event="rowSelect" update="#{cc.attrs.rowSelectUpdate}"/>
                <p:column id="id" headerText="id">
                    <h:outputText value="#{rowFormation.id}"/>
                </p:column>
                <p:column id="libelle" headerText="Libellé">
                    <h:outputText value="#{rowFormation.libelle}"/>
                </p:column>
            </p:dataTable>
        </h:form>
    </cc:implementation>
</html>
```

Utilisation
-----------

Déclaration des composants dans l'entête de la facelet.
```
<?xml version='1.0' encoding='UTF-8' ?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:h="http://xmlns.jcp.org/jsf/html"
      xmlns:p="http://primefaces.org/ui"
      xmlns:f="http://xmlns.jcp.org/jsf/core"
      xmlns:dav="http://java.sun.com/jsf/composite/dav">
```

Utilisation du composant

```
<dav:formationListe 
   value="#{formationsManagedBean.formations}"
   selection="#{sessionFormationManagedBean.sessionFormation.formation}"
   rowSelectUpdate=":nouvelle-session"/>
```