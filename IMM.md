# In Memory Model

The In Memory Model, or IMM for short, is a tree-based data structure for accessing the information found in the CSV files.

The CSV files do not provide data such as parallels in a ready for consumption form. The IMM builds all the parallel relationships when it initiates. It also determines all the relationships between various kinds of objects, forming a vast tree/graph structure which is in a ready to consume form. The IMM lives in the `sc.scimm` model. It takes a few seconds to build when the server initiates.

```python
imm = sc.scimm.imm()
sn1 = imm.suttas['sn1.1'].subdivision # Returns a Subdivision object
sn1.suttas # Returns a list of suttas in the sn1 subdivision
sn1.name # Returns the name of the sn1 subdivision
```

The IMM leans heavily on the [[TIM]] when textual information is not available in the CSV files.