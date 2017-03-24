## Introduction

This page details the software flowchart involved in the streaming.

## Video Streaming Method

Image data is retrieved through the preview frame callback. The data is retrieved as NV21 byte [] data, which is then converted and compressed into JPEG format prior to transmission.

## Transmission

The data is transmitted using the Java Socket API. The first data packet informs the client of how big the JPEG image is. The second data packet contains the JPEG byte[] image.

## Data Management

Because the threads are not synchronised, I use a data Management class to store and retrieve data, as well as to keep track of when data can be retrieved and transmitted.

![](https://ivanchewproject.files.wordpress.com/2017/03/wifi-client-framework.png?w=739)