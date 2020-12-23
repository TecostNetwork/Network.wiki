Composant PrimeFaces : [https://primefaces.github.io/primefaces/8_0/#/components/accordionpanel](https://primefaces.github.io/primefaces/8_0/#/components/accordionpanel)

### Ajout de boutons dans les headers des tabs

![](https://user-images.githubusercontent.com/74962829/103001397-35007780-452d-11eb-9374-1e969a9305ce.png)

Le accordion ne gère pas les `<f:facet name="actions">`. Pour produire un résultat similaire on utilise un `<f:facet name="title">` avec comme contenu le texte et un `<span class="ui-t-accordion-actions">`. Attention, on ne peut plus utiliser l'attribut title du `<p:tab>` si on utilise le facet title.

```
<p:tab id="tabX">   
   <f:facet name="title">
      <t:out value="#{​​​to.my.title}​​​​​​​​​​"/>
      <span class="ui-t-accordion-actions">
         <p:commandButton id="btnXxx" />
      </span>
   </f:facet>
   ..... contenu du panel .....
</p:tab>
```