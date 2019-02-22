## Overview
This library defines the core entities library required for a Domos system. It includes entities required to define users, internal credentials, external trusted authentication data by Identity Providers such as OAuth implementations and the base security mechanism.

## Security Ontology
Domos has three layers of access control, which are used by the [Logic Layer library](https://github.com/grammophone/Grammophone.Domos.Logic)
built on top of this library and the [Access Checking library](https://github.com/grammophone/Grammophone.Domos.AccessChecking). These layers are:
1. Access control over domain entities, i.e. whether the current user can create, read, write, delete entities. 
2. Access Control whether "manager" objects can be obtained from a logic session, for executing logic of
3. Access control over `StatePath` execution in workflows, i.e. the right to execute a transition from a previous state to a next state over some stateful entity.