The Java wrapper is quite simple, as it does not need to do a lot. 

## Parsing and Reading a File

```java
InputStream stream = ...;
WorldReader reader = new WorldReader(stream);
World world = reader.parse();

...
```

## Saving to a file

```java
OutputStream stream = ...;
World world = ...;

WorldWriter writer = new WorldWriter(world);
writer.write(stream);

...
```

## Making a new world from scratch

```java
World world = new World();
Map<Position, Shape> shapes = new HashMap<>();

// Do whatever you wish to do 
shapes.put(new Position(3, 3), new Shape(ShapeType.CUBE, 1, "a"));
world.setShapes(shapes);

// Setting the needed values. In the future, these could be inferred, but for now, a copy-paste will do world.setSoftwareVersion("7.1.0.17405");
world.setOperatingSystem("wnds:Windows Server 20126.2");
world.setFileType("WldF");
world.setTimestampsList("C0");
```

## Validating a file created by another wrapper
```java
InputStream stream = ...;
WorldValidator validator = new WorldValidator(stream);
validator.validate();
```