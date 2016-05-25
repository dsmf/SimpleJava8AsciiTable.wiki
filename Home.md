Problem: Logging tabluar data e.g.:

    Description       | Material No | Spare Code | Total Quantity | Unit | Unit Price | Total Price
    Foo Bar           |    20204065 |          V |           2,00 |   ST |       3,00 |        6,00
    Bar Foo           |    20270808 |          E |           1,00 |   ST |       1,00 |        1,00
    Foo               |    20204066 |          E |           8,20 |    M |       4,00 |       32,80
    Bar               |    20204069 |          V |          12,00 |   ST |       2,00 |       24,00

A simple generic solution is the class TextTable in this repository. It can be used as follows:

	// Eine Collection mit Pojos (in meinem Fall SumSheetEntry)
	final Collection<SumSheetEntry> data = ...
	 
	final ArrayList<Col<SumSheetEntry>> cols = new ArrayList<>();
	 
	// Spaltendef:     Überschrift,       Attribut als String Extraktor via Lambda/Methodenreferenz,          Spaltenorientierung                                     
	cols.add(new Col<>("Description",     SumSheetEntry::getDescription,                                      Col.Orientation.LEFT));
	cols.add(new Col<>("Material No",     SumSheetEntry::getMaterialNo,                                       Col.Orientation.RIGHT));
	cols.add(new Col<>("Spare Code",      SumSheetEntry::getSpareCode,                                        Col.Orientation.RIGHT));
	cols.add(new Col<>("Total Quantity",  r -> String.format("%.2f", r.getTotalQuantity().doubleValue()),     Col.Orientation.RIGHT));
	cols.add(new Col<>("Unit",            SumSheetEntry::getUnit,                                             Col.Orientation.RIGHT));
	cols.add(new Col<>("Unit Price",      r -> String.format("%.2f", r.getUnitPrice().doubleValue()),         Col.Orientation.RIGHT));
	cols.add(new Col<>("Total Price",     r -> String.format("%.2f", r.getTotalPrice().doubleValue()),        Col.Orientation.RIGHT));
	 
	// Die Collection mit den oben definierten Spalten als Tabellen über LOG.debug ausgeben:
	new TextTable<SumSheetEntry>(cols).print(data, s -> LOG.debug(s));
	 
	// statt LOG.debug könnte man oben natürlich auch LOG.info o.ä. hineingeben