### Sample 
We will first look at how Pravega Schema Registry is used in pravega application. Schema Registry comes with serializers for different serialization formats like avro protobuf and json. 
These serializers hide away all the interaction and stamping of data with schema registry generated encoding identifiers. 
All the interaction with schema registry service is transparent to the user. They merely need to provide the schema registry URL and instantiate a serializer. 

The following example demonstrates how schema registry avro serializer can be used with pravega clients to read and write avro data into pravega stream. 
Here, `User` is an avro generated java class. This is the object that will be written into and read from pravega streams. 

SchemaRegistry's SerializerFactory provides avro serializers and deserializers that are instantiated with AvroSchema for User class. 
The following is an example of detailed configuration that tells the SerializerFactory to automatically create the schema registry `Group` and automatically register the supplied schema before using it. The defaults for these are to not create the group and not add schema automatically. 

```
    String groupId = GroupIdGenerator.getGroupId(Type.QualifiedStreamName, scope, stream);
    
    // create serializer and deserializer
    SchemaRegistryClientConfig config = SchemaRegistryClientConfig.builder()
	        .schemaRegistryUri(registryUri).build()).build();
    
    SerializerConfig serializerConfig = SerializerConfig.builder()
	        .groupId(groupId).registryConfig(config)
                .autoCreateGroup(SerializationFormat.Avro).autoRegisterSchema(true)                
                .build();
    
    Serializer<User> serializer = SerializerFactory
	        .avroSerializer(serializerConfig, AvroSchema.of(User.class));
    // writer 
    EventStreamWriter<User> writer = clientFactory.createEventWriter(
	        stream, serializer, EventWriterConfig.builder().build());
    writer.writeEvent(new User("test", 1000)).join();

    // reader
    readerGroupManager.createReaderGroup(rg, ReaderGroupConfig.builder()
	             .stream(NameUtils.getScopedStreamName(scope, stream)).build());

    Serializer<User> deserializer = SerializerFactory.avroDeserializer(
	                serializerConfig, AvroSchema.of(User.class));

    EventStreamReader<User> reader = clientFactory.createReader(
	                "r1", rg, deserializer, ReaderConfig.builder().build());
    EventRead<User> event = reader.readNextEvent(1000);
```

### Schema registry components 
There are three main components involved in schema registry.
1.    Service – REST endpoint
2.    REST client
3.    Serializers

Registry service exposes management and data path apis. 
Management apis –
1.    `createGroup(GroupId, GroupProperties)`
2.    `addSchemaToGroup(GroupId, SchemaInfo)`
3.    `addCodecToGroup(GroupId, CodecType)`
4.    `updateGroupPolicy(GroupId, SchemaValidationRules)`
5.    `deleteGroup(GroupId)`
6.    various `Read` apis like getSchemas getLatestSchema etc for getting schemas and codecs within a group. 

Data path apis –
1.    `getEncodingId(SchemaVersion, CodecType)`
2.    `getEncodingInfo(encodingId)`

Typically management apis can be invoked using any of the following rest clients:
1.    Invoking rest api directly
-    Curl, UI etc
2.    Programmatically
-    Schema Registry rest Client implementation in java

### Programmatic usage of Schema Registry 
We will focus on the programatic usage of schema registry in this document. REST api documentation is available [here](https://github.com/pravega/schema-registry/wiki/REST-documentation).

### Schema registry client 
Instantiate schema registry client:
```
    SchemaRegistryClientConfig config = SchemaRegistryClientConfig.builder()
	                                   .schemaRegistryUri(registryUri).build();
    SchemaRegistryClient client = SchemaRegistryClientFactory.createRegistryClient(config);
```

### Serializers 
Data path apis can also be invoked using REST clients but are typically meaningful while using schema registry supplied serializers. The invocation of data path apis is transparent to the user using these serializers. 

To instantiate serializers, users will supply a serializer configuration and the schema to use. 
Example serializer config:
```        
    // with registry client config 
    SerializerConfig serializerConfig = SerializerConfig.builder()
                                    .groupId(groupId)
                                    .registryConfigOrClient(Either.left(config))
                                    .build();

    // with registry client
    SerializerConfig serializerConfig2 = SerializerConfig.builder()
                                    .groupId(groupId)
                                    .registryConfigOrClient(Either.right(client))
                                    .build();
```

Instantiating a serializer is as simple as calling the appropriate factory method with the config and schema. 
example serializer:
```
    // avro
    Serializer<User> serializer = SerializerFactory.avroSerializer(
	            serializerConfig, AvroSchema.of(User.class));

    // protobuf 
    ProtobufSchema<Protobuf.User> schema = ProtobufSchema.of(
	                Protobuf.User.class, descriptorSet);
    Serializer<Protobuf.User> serializer = SerializerFactory.protobufSerializer(
	                serializerConfig, schema);

    // json
    Serializer<MyUser> serializer = SerializerFactory.jsonSerializer(
	                serializerConfig, JSONSchema.of(MyUser.class));
```


### Add group 
As first step, the user needs to create schema group. Then it can add schemas and codecs to the group. Or use data path apis by instantiating Serializers to encode and decode user objects. 
Create Group can be created in two ways programmatically:
-    Instantiate Registry Client and call addGroup api on it
```
        client.addGroup(groupId, serializationFormat, schemaValidationRules, 
		                true, Collections.emptyMap());
```
-    Set `autoCreateGroup` in SerializerConfig
```
   SerializerConfig serializerConfig = SerializerConfig.builder()
                        .groupId(groupId)
                        .autoCreateGroup(SerializationFormat.Avro)
                        .registryConfigOrClient(Either.left(config))
                        .build();

   SerializerConfig serializerConfig = SerializerConfig.builder()
                        .groupId(groupId)
                        .autoCreateGroup(SerializationFormat.Avro, 
						    Compatibility.backward(), true)
                        .registryConfigOrClient(Either.left(config))
                        .build();

```

### Add Schema
Similar to add group, addSchema can also be performed in two ways programmatically:
-    Call addSchema api on schema registry client
```
        SchemaInfo schemaInfo = new SchemaInfo("User", SerializationFormat.Avro, 
                schema.toString().getBytes(Charsets.UTF_8), ImmutableMap.of());

        VersionInfo version = client.addSchema(group, schemaInfo);

```
-    Set autoRegisterSchema in serializer config and use it with a schema while instantiating a serializer. The schema will be auto registered 
by the serializer factory before instantiating the serializer.  
```
        SerializerConfig serializerConfig = SerializerConfig.builder()
                    .groupId(groupId)
                    .autoRegisterSchema(true)
                    .registryConfigOrClient(Either.left(config))
                    .build();
```

### Schema container objects
The serializer factory accepts schemas encapsulated under an implemetation of schema container interface. We provide implementation for `AvroSchema`, `ProtobufSchema` and `JSONSchema` with the serializers. For custom serialization format, users need to wrap their schema under a SchemaContainer object that is capable of converting the schema object to `SchemaInfo` object as defined by schema registry client. 

All three of AvroSchema, ProtobufSchema and JSONSchema can be used for both typed and generic schema objects.
```
    // avro
    AvroSchema<User> schema = AvroSchema.of(User.class);
    AvroSchema<GenericRecord> schema = AvroSchema.of(avroSchemaObj);

    // protobuf 
    ProtobufSchema<Protobuf.Message1> schema = ProtobufSchema.of(
	            Protobuf.Message1.class, descriptorSet);
    ProtobufSchema<DynamicMessage> schema = ProtobufSchema.of(
	              "Protobuf.Message1", descriptorSet);

    // json
    JSONSchema<MyUser> schema = JSONSchema.of(MyUser.class);
    JSONSchema<Object> serializer = JSONSchema.of("MyUser", jsonSchemaString);
```


### Serializer Factory
Serializer factory class is used to create different types of serializers. 
For each of protobuf, avro and json, serializer factory provides serializer and deserializer implementations that can be used in pravega clients.
These serializers will transparently communicate with schema registry, and serialize/deserialize java objects. 
There is support for both typed java objects and serialization system specific generic record deserialization. 

Example of avro serializers and deserializers (similar set of serializers and deserializers available for protobuf and json)
```
    /**
     * Creates a typed avro serializer for the Schema. The serializer implementation returned from this method is
     * responsible for interacting with schema registry service and ensures that only valid registered schema can be used.
     * <p>
     * Note: the returned serializer only implements {@link Serializer#serialize(Object)}.
     * It does not implement {@link Serializer#deserialize(ByteBuffer)}.
     *
     * @param config     Serializer Config used for instantiating a new serializer.
     * @param schemaData Schema data that encapsulates an AvroSchema
     * @param <T>        Type of event. It accepts either POJO or Avro generated classes and serializes them.
     * @return A Serializer Implementation that can be used in {@link io.pravega.client.stream.EventStreamWriter} or
     * {@link io.pravega.client.stream.TransactionalEventStreamWriter}.
     */
    public static <T> Serializer<T> avroSerializer(SerializerConfig config, AvroSchema<T> schemaData);

    /**
     * Creates a typed avro deserializer for the Schema. The deserializer implementation returned from this method is
     * responsible for interacting with schema registry service and validate the writer schema before using it.
     * <p>
     * Note: the returned serializer only implements {@link Serializer#deserialize(ByteBuffer)}.
     * It does not implement {@link Serializer#serialize(Object)}.
     *
     * @param config     Serializer Config used for instantiating a new serializer.
     * @param schemaData Schema data that encapsulates an AvroSchema
     * @param <T>        Type of event. The typed event should be an avro generated class. For generic type use {@link #avroGenericDeserializer}
     * @return A deserializer Implementation that can be used in {@link io.pravega.client.stream.EventStreamReader}.
     */
    public static <T extends IndexedRecord> Serializer<T> avroDeserializer(SerializerConfig config,
                                                                           AvroSchema<T> schemaData);

    /**
     * Creates a generic avro deserializer. It has the optional parameter for schema.
     * If the schema is not supplied, the writer schema is used for deserialization into {@link GenericRecord}.
     * <p>
     * Note: the returned serializer only implements {@link Serializer#deserialize(ByteBuffer)}.
     * It does not implement {@link Serializer#serialize(Object)}.
     *
     * @param config     Serializer Config used for instantiating a new serializer.
     * @param schemaData Schema data that encapsulates an AvroSchema. It can be null to indicate that writer schema should
     *                   be used for deserialization.
     * @return A deserializer Implementation that can be used in {@link io.pravega.client.stream.EventStreamReader}.
     */
    public static Serializer<GenericRecord> avroGenericDeserializer(SerializerConfig config,
                                                                    @Nullable AvroSchema<GenericRecord> schemaData);

```
Example writer:
```
    SerializerConfig serializerConfig = SerializerConfig.builder()
             .groupId(groupId)
             .registryConfigOrClient(Either.left(config))
             .build();

    AvroSchema<User> schema = AvroSchema.of(User.class);
    Serializer<User> serializer = SerializerFactory.avroSerializer(
	          serializerConfig, schema);
```
Example reader:
```
    // Deserialize into typed java object
    Serializer<User> deserializer = SerializerFactory.avroDeserializer(
	          serializerConfig, schema);
        
    // Use writer schema to deserialize into generic record
    Serializer<GenericRecord> genericDeserializer = SerializerFactory.
	          avroGenericDeserializer(serializerConfig, null);
```

#### Multiple Event Types within same pravega stream
To support scenarios where multiple types of objects could be written into same pravega stream, SerializerFactory provides `multiType serializers and deserializers`. Similar serializers and deserializers are also available for Protobuf and json. 
This is typically beneficial for event sourcing and message bus or microservice communication scenarios. 
``` 
    /**
     * A multiplexed Avro serializer that takes a map of schemas and validates them individually.
     *
     * @param config  Serializer config.
     * @param schemas map of avro schemas.
     * @param <T>     Base Type of schemas.
     * @return a Serializer which can serialize events of different types for which schemas are supplied.
     */
    public static <T extends IndexedRecord> Serializer<T> avroMultiTypeSerializer(SerializerConfig config,
                                                                                  Map<Class<? extends T>, AvroSchema<T>> schemas);

    /**
     * A multiplexed Avro Deserializer that takes a map of schemas and deserializes events into those events depending
     * on the object type information in {@link EncodingInfo}.
     *
     * @param config  Serializer config.
     * @param schemas map of avro schemas.
     * @param <T>     Base type of schemas.
     * @return a Deserializer which can deserialize events of different types in the stream into typed objects.
     */
    public static <T extends SpecificRecordBase> Serializer<T> avroMultiTypeDeserializer(
            SerializerConfig config, Map<Class<? extends T>, AvroSchema<T>> schemas);

    /**
     * A multiplexed Avro Deserializer that takes a map of schemas and deserializes events into those events depending
     * on the object type information in {@link EncodingInfo}.
     *
     * @param config  Serializer config.
     * @param schemas map of avro schemas.
     * @param <T>     Base type of schemas.
     * @return a Deserializer which can deserialize events of different types in the stream into typed objects or a generic
     * object
     */
    public static <T extends SpecificRecordBase> Serializer<Either<T, GenericRecord>> avroTypedOrGenericDeserializer(
            SerializerConfig config, Map<Class<? extends T>, AvroSchema<T>> schemas);
```

Example writer and reader for multi type:
In following code example, `User` and `Address` are avro generated java classes. 
```
    SerializerConfig serializerConfig = SerializerConfig.builder()
                                            .groupId(groupId)
                                            .autoCreateGroup(serializationFormat,
                                                Compatibility.backward(),
                                                true)
                                            .autoRegisterSchema(true)
                                            .registryConfigOrClient(Either.right(client))
                                            .build();

    // add schemas into a map or type to schema.
    Map<Class<? extends SpecificRecordBase>, AvroSchema<SpecificRecordBase>> map = new HashMap<>();
    map.put(User.class, AvroSchema.ofBaseType(User.class));
    map.put(Address.class, AvroSchema.ofBaseType(Address.class));
        
    Serializer<SpecificRecordBase> serializer = SerializerFactory.avroMultiTypeSerializer(
	            serializerConfig, map);
    EventStreamWriter<SpecificRecordBase> writer = clientFactory.createEventWriter(
	            stream, serializer, 
				EventWriterConfig.builder().build());
    writer.writeEvent(new User("username"));
    writer.writeEvent(new Address("address", zipCode));
```

```
    Serializer<SpecificRecordBase> deserializer = SerializerFactory
	            .avroMultiTypeDeserializer(serializerConfig, map);
    EventStreamReader<SpecificRecordBase> reader = clientFactory
	            .createReader("r1", rg, deserializer, 
				ReaderConfig.builder().build());

    EventRead<SpecificRecordBase> event1 = reader.readNextEvent(10000);
    assertTrue(event1.getEvent() instanceof User);
    EventRead<SpecificRecordBase> event2 = reader.readNextEvent(10000);
    assertTrue(event2.getEvent() instanceof Address);
```

### Custom serializers 
Users can also supply their custom serializers and deserializers which the serializer factory will use for serializing and deserializing the payload while taking care of all interactions with schema registry service away from the serializer. 
```
    /**
     * A serializer that uses user supplied implementation of {@link PravegaSerializer} for serializing the objects.
     * It also takes user supplied schema and registers/validates it against the registry.
     *
     * @param config     Serializer config.
     * @param schema     Schema for the object to serialize
     * @param serializer user supplied serializer
     * @param <T>        Type of object to serialize
     * @return Serializer that uses user supplied serialization function for serializing events.
     */
    public static <T> Serializer<T> customSerializer(SerializerConfig config, SchemaContainer<T> schema, PravegaSerializer<T> serializer);

    /**
     * A deserializer that uses user supplied implementation of {@link PravegaDeserializer} for deserializing the data into
     * typed java objects.
     *
     * @param config       Serializer config.
     * @param schema       optional Schema for the object to deserialize
     * @param deserializer user supplied deserializer
     * @param <T>          Type of object to deserialize
     * @return Deserializer that uses user supplied deserialization function for deserializing payload into typed events.
     */
    public static <T> Serializer<T> customDeserializer(SerializerConfig config, @Nullable SchemaContainer<T> schema,
                                                       PravegaDeserializer<T> deserializer);
```

The user supplied serializer and deserializer can be used with above factory methods for custom serialization formats. The user will supply their custom schema bytes wrapped under the schemaInfo object. The registry will register the schema for the group without attempting to parse the schema. 
Note: for custom schema formats and custom serializers registry merely serves the schemas to the deserializers. 
```
    SchemaInfo schemaInfo = new SchemaInfo("User", serializationFormat, myPojoSchemaBytes, Collections.emptyMap());
    MySerializer mySerializer = new MySerializer();

    Serializer<MyPojo> serializer = SerializerFactory.customSerializer(
	            config, () -> schemaInfo, mySerializer);
    EventStreamWriter<MyPojo> writer = clientFactory.createEventWriter(
	            stream, serializer, EventWriterConfig.builder().build());

    MyDeserializer<MyPojo> myDeserializer = new MyDeserializer();
    Serializer<MyPojo> deserializer = SerializerFactory.customDeserializer(
	            serializerConfig, () -> null, myDeserializer);
    EventStreamReader<MyPojo> reader = clientFactory.createReader(
	            "r1", rg, deserializer, ReaderConfig.builder().build());
```

### Multiple format support within same pravega stream
There are some additional deserializers that are provided by SerializerFactory. These include multiFormatDeserializer, which can read the encoding information in the payload and based on the serialization format (one of avro protobuf and json) it deserializes the event into the serialization system specific generic java object. 
There is another flavour which converts the deserialized object into a json string, whereby allowing reader applications to work with jsons while writers could write data into any of avro, protobuf or json. 
```
    // region multi format deserializer
    /**
     * A deserializer that can read data where each event could be written with different serialization formats.
     *
     * @param config serializer config
     * @return a deserializer that can deserialize protobuf, json or avro events into java objects.
     */
    public static Serializer<Object> multiFormatGenericDeserializer(SerializerConfig config);

    /**
     * A deserializer that can read data where each event could be written with different serialization formats and 
     * deserializes and converts them to a json string.
     *
     * @param config serializer config
     * @return a deserializer that can deserialize protobuf, json or avro events into java objects.
     */
    public static Serializer<String> deserializerAsJsonString(SerializerConfig config);
```

### Codecs
Schema registry serializers also support codecs. CodecType is supplied with the config while instantiating a serializer. 
Serializer library provides implementation for snappy and gzip codecs and has support for custom user defined codec types too. For serializers, users can supply the codec type. By default three decoders are included with each deserializer - decoders for `snappy`, `gzip` and `none` codec types. If no codec is supplied for serializer, CodecType.none is used. 
```
    SerializerConfig serializerConfig = SerializerConfig.builder()
         .groupId(groupId)
         .codec(CodecFactory.snappy())
         .registryConfigOrClient(Either.right(client))
         .build();
```

Custom codec type support is also supported by registry. 
Users can create their custom codecs and use custom codecType and register the codec type with the registry service. 
The encoding-decoding libraries for custom codec type needs to be available with writer and reader applications. 
```
    Codec myCodec = new Codec() {
        @Override
        public CodecType getCodecType() {
            return CodecType.custom("MyCustomCodecType", Collections.emptyMap());
        }

        @Override
        public ByteBuffer encode(ByteBuffer data) {
            // custom encoding logic
        }

        @Override
        public ByteBuffer decode(ByteBuffer data) {
            // custom decoding logic
        }
    };
```
Usage with writers and readers:
``` 
    SerializerConfig serializerConfig = SerializerConfig.builder()
             .groupId(groupId)
             .codec(myCodec)
             .autoRegisterCodec(true)
             .registryConfigOrClient(Either.right(client))
             .build();

    SerializerConfig deserializerConfig = SerializerConfig.builder()
             .groupId(groupId)
             .decoder(myCodec.getCodecType(), myCodec::decode)
             .registryConfigOrClient(Either.right(client))
             .build();
```