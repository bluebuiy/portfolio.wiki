I am creating a plugin for Unreal Engine that implements non-blueprint data records.  It supplies a c++ api for gameplay to access and use data records in a type-safe manner.  This is accomplished with a plugin to Unreal Header Tool, which injects the necessary data for the templated reference types to work.

Example of a templated reference:
```
UPROPERTY()
TMarRef<FMarTestRecord> TestReference;
```
