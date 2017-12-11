### Example of XML Schema

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schema xmlns="http://www.w3.org/2001/XMLSchema" targetNamespace="http://www.zhamri.com/Student"
	xmlns:tns="http://www.zhamri.com/Student" elementFormDefault="qualified">

	<element name="student" type="tns:Student" />

	<complexType name="Student">
		<sequence>
			<element name="matrik" type="int" />
			<element name="name" type="string" />
			<element name="majoring" type="string" />
		</sequence>
	</complexType>

</schema>