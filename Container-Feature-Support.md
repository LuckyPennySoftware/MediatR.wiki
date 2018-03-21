The samples try to exercise a number of common usage patterns across containers. All of the containers support basic usage, but some advanced features are only available from certain containers:

| Container / Feature | ASP.NET Core DI | Autofac | DryIoc | DryIocZero | LightInject | Ninject | SimpleInjector | StructureMap | BlueMilk | Unity | Castle Windsor |
| ------------------- | --------------- | ------- | ------ | ------ | ----------- | ------- | -------------- | ------------ | -------- | ----- | -------------- |
| Request Handler | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Void Handler | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Pipeline Behavior | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Pre-Processor | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Post-Processor | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Constrained Post-Processor | N | Y | Y | Y | Y | N | Y | Y | Y | N | Y |
| Ordered Behaviors | N | Y | Y | Y | N | Y | Y | Y | Y | Y | Y |
| Notification Handler | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Notification Handlers | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y | Y |
| Constrained Notification Handler | N | Y | Y | Y | Y | N | Y | Y | Y | N | Y |
| Covariant Notification Handler | N | N | Y | Y | Y | Y | Y | Y | Y | N | Y |