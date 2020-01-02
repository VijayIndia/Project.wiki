1)Create Wsdl File containing in the following order

               a)Types -SimpleType,ComplexType

               b)Element -Create Element and map it with predefined types and userdefined types -simpleType,complexType

               b)Messages -Grouping multiple elements as a single requestObject and single responseObject

               c)PortTypes -Grouping multiple operations together as a single object

               d)binding - Specify Document Style ,Binding 'PortType' with 'Soap' Operation

               e)service - Specifying the Service Parameters,Url

2)Adding Plugins:

               a)org.apache.cxf:cxf-codegen-plugin //Its used to generate Java Code from Wsdl

               b)org.codehaus.mojo:build-helper-maven-plugin //Its used to add the generated Java classes to the project

3)Adding Dependency:
             
               a)javax.xml.bind:jaxb-api//Adding JAXB jar to the Project

4)Adding CXF Servlet Mapping:

               a)Adding Servlet Mapping for "org.apache.cxf.transport.servlet.CXFServlet"
 
5)