Notes:
```
Erstellt in plugin.xml von Attributes 
<extension
+         point="org.eclipse.core.contenttype.contentTypes">
+      <content-type
+            base-type="org.eclipse.core.runtime.xml"
+            id="de.ovgu.featureide.fm.attributes.extendedFeatureModel"
+            name="Extended Feature Model"
+            priority="normal">
+         <describer
+               class="org.eclipse.core.runtime.content.XMLRootElementContentDescriber2">
+            <parameter
+                  name="element"
+                  value="extendedFeatureModel">
+            </parameter>
+         </describer>
+      </content-type>
+   </extension>

Benutzung in plugin.xml in FM.UI 

+   <contentTypeBinding
+         contentTypeId="de.ovgu.featureide.fm.attributes.extendedFeatureModel">
+   </contentTypeBinding>



```

- FactoryManager Nullcheck in ActivatorKlasse
- Chekbox für neue FeatureModelling Projekte für Extended Feature Models wenn installiert ist.
-Kontextmenü auf extended feature models für featureide fehlt