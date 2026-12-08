FROM alpine:3.24 AS certs

RUN apk add --no-cache ca-certificates
COPY  --from=crmsdechets.azurecr.io/zscaler:latest /usr/share/ca-certificates/ZscalerRootCertificate-2048-SHA256.crt /usr/local/share/ca-certificates/

RUN update-ca-certificates

FROM anchore/syft:latest

COPY --from=certs \
     /etc/ssl/certs/ca-certificates.crt \
     /etc/ssl/certs/ca-certificates.crt


#Exemple of usage:
#docker build --progress=plain -t crmsdechets.azurecr.io/syft .
#docker run --rm -v /var/run/docker.sock:/var/run/docker.sock custom-syft scan docker:acrcircularchainsoprd.azurecr.io/circularchain-php:2.5.1 -v
#docker push crmsdechets.azurecr.io/syft
