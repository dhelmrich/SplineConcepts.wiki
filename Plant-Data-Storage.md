# Using RSML to Store more Plant Data

## General Idea

We extend RSML to accommodate more functional and even more structural information.

## Review: Root System Markup Language

> Guillaume Lobet, Michael P. Pound, Julien Diener, Christophe Pradal, Xavier Draye, Christophe Godin, Mathieu Javaux, Daniel Leitner, Félicien Meunier, Philippe Nacry, Tony P. Pridmore, Andrea Schnepf, Root System Markup Language: Toward a Unified Root Architecture Description Language  , Plant Physiology, Volume 167, Issue 3, March 2015, Pages 617–627, [10.1104/pp.114.253625](https://doi.org/10.1104/pp.114.253625)

The setup of an RSML file is as follows. The structure if based off XML, with the main tags being `<scene>`, `<plant>`, and `<organ>` (mostly specific, such as `<root>`). The shape and further information, such as age, is stored in `<geometry><polyline>` and `<properties>` respectively.

<details closed>
<summary>RSML File structure example</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rsml xmlns:po="http://www.plantontology.org/xml-dtd/po.dtd">
  <metadata>
    <version>1.0</version>
    <unit>pixel</unit>
    <resolution>1</resolution>
    <last-modified>2014-05-25T19:28:14.124385</last-modified>
    <file-key>beetroot_0</file-key>
    <time-sequence>
      <label>beetroot</label>
      <index>0</index>
      <unified>true</unified>
    </time-sequence>
    <property-definitions>
      <property-definition>
        <label>parent-node</label>
        <type>integer</type>
      </property-definition>
    </property-definitions>
  </metadata>
  <scene>
    <plant id="1" label="P">
      <root id="2" label="A">
        <geometry>
          <polyline>
            <point x="467.0" y="81.5" z="0"/>
            <point x="473.0" y="105.0" z="0"/>
            <point x="482.562312938" y="148.181295917" z="0"/>
          </polyline>
        </geometry>
        <functions>
          <function name='diameter' domain='polyline'>
            <sample>27.50021</sample>
            <sample>27.965532</sample>
            <sample>28.918854</sample>
          </function>
        </functions>  
        <root id="14" label="A">
          <properties>
            <parent-node value="3"/>
          </properties>
          <geometry>
            <polyline>
              <point x="486.5" y="191.0" z="0"/>
            </polyline>
          </geometry>
          <functions>
            <function name='diameter' domain='polyline'>
              <sample>18.701403</sample>
            </function>
          </functions>          
        </root>
      </root>
    </plant>
  </scene>
</rsml>
```

</details>

### Problem: XML Properties

By definition, XML is extensible. This also means that very quickly, there could be deviations in terms of the interpretation of this file format. Other file formats do not encounter this issue, but are also by definition more restrictive regarding what data can be stored.



## Proposal: RSML Shape Extensions

We propose to extend RSML to store more data, such as organ shape data, in a more structured way. This is done by adding a new tag `<shape>` to the RSML file. Using this tag, it would be possible to store certain parts of the data that are not directly related to how the plant is simulated or represented in CPlantBox, but rather to store additional information that is relevant for the geometrization and usage in other software such as Unreal Engine or DART or HELIOS.

### Example: Pseudostem Visualization

A Pseudostem is functionally a type of stem, but it is not a stem in the classical sense. It is a collection of leaf sheaths that are tightly packed together. To visualize this, however, it is necessary to know the shape of the individual leaf sheaths. This is not possible with the current RSML format, particularly considering that using a standard organ description for this would be misleading, but also trying to use the leaf organs collectively by using their shape would be too complex and not visualize very well.