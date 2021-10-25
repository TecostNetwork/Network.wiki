Exemple d'appel à la popup

```

public void showHistory(ActionEvent e) {
	Antecedent antecedent = BeanResolver.getBean(Antecedent.class);
	antecedent = antecedent.reload();
	AntecedentService.initialize(antecedent);
	ModalDataTable.show(AntecedentService.createHistoryTable(antecedent.getVersions()), Translator.$("/Antecedent/Antecedent modification history"));
}
```