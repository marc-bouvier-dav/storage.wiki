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

