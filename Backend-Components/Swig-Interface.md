## Introduction

Swig connects the backend (c++ files under swig_inteface) with go (files under pkg/transfer) such that the functions and structures written in c++ can be used as functions in go (structures can also be used but the type must be implemented in the *transfer.swigcxx*). The Frontend sends requests to the Backend go code and go needs to call the functions in the c++, which handles the database. 

## Description

~ 300 words

### File List

List all files in the current component.

pkg/transfer
cpp/include/swig_interface

### Dependencies

Describe how the current component interacts with others.

## Limitation and Improvement

Detailed descriptions for each limitation and possible improvement. Use example to illustrate when possible.

## Related Pull Requests

List all the pull requests related to the current component.