Hier werden Abweichungen von den im Repo hinterlegten ersten Mappings festgehalten.

### Person
Date-of-Life: Autogeneriert und irrelevant -> Für Geburtszeit kann falls notwendig also auch eine beliebige Zeit gewählt werden (zB 0:00)


### Case -> Observation-Period und Visit-Occurence
Sind nicht das Gleiche. Die observation_period schließt mehrere visit_occurences (Fälle oder Aufenthalte im Krankenhaus) mit ein, ist somit also größer und umfasst den gesamten Beobachtungszeitraum (idealerweise von Geburt bis Tod).

Bedeutet für uns: Case  -> Visit-Occurence. 
Ggf könnten wir uns die Observation-Period auch noch zusammenbasteln: Alle Cases mit derselben Patient-Id dürften eine. Observation-Period sein, mit dem frühesten Start-Datum als Startzeit der Observation und der spätesten End-zeit als Ende der Observation.
Allerdings sind die Pseudo-Daten dafür zu schlecht. Es gibt End-Daten die zeitlich vor den Start-Daten liegen. Daher erstmal mit den Mediziner absprechen.

### TypeConcepts
Anscheinend komplizierter. Müssen Fremdschlüssel zu anderen Concepts sein. Analog zu dem Diagnosis: ICD10GM -> SNOMED ID's, aber mit anderen Tabellen

### Measurements
Nur Ucum-Units verwenden. Das Feld "Is_Normal" können wir über "value_as_concept" (Positive, Negative) abbilden. Ggf. auch "value_as_test" etc. überschreiben, da dies die wichtigteste Information ist.