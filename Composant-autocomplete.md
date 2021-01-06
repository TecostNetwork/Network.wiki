Le tag `<t:autoComplete multiple="true" />` remplace le tag `sic:multiAutoComplete`

L'attribbut 

`value`

 doit être une implémentation de 

`java.util.Collection`

```
<h:panelGroup id="autocompleteMultipleWrapper">
	<t:autoComplete id="autocompleteMultiple" 
		completeMethod="#{testPrimefaceComponents.autoCompletePatient}" 
		labelMethod="#{testPrimefaceComponents.patientDisplayName}"
		value="#{testPrimefaceComponents.selectedAutocompletePatients}"
		var="patient"
		multiple="true">
		
		<p:ajax event="itemSelect" update="autocompleteMultipleOut"/>
		<p:ajax event="itemUnselect" update="autocompleteMultipleOut"/>
	</t:autoComplete> 
		 
	<t:out id="autocompleteMultipleOut" value="#{testPrimefaceComponents.selectedAutocompletePatients}" />
</h:panelGroup>
```