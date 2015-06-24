# Login and Session Authorization

## Introduction

**THIS IS STILL A WORK IN PROGRESS**

This page describes the login and session authorization for the ChRIS web service. Essentially, on login, the service sends a token and a seed back to the client. The next subsequent API call passes a hash function of the token and the seed to the service. If this hash is correct, then the API call is honored, and a new seed is returned to the client. This seed is then used to seed the hash for the next API call. 

