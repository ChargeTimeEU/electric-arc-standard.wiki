# Common trust charging flow #
In order to start a charging session on an unfamiliar operator, a common trusted party is introduced.

If both of the operators trust the trusted party, then they'll be able to trust each other.

## Flow ##
![](https://raw.githubusercontent.com/ChargeTimeEU/electric-arc-standard/master/common_trust_charging-flow.jpg)

Operator1 has a customer who wants to charge on a charge phone of an unfamiliar operator (operator1). Operator1 asks a trusted party (issuer) if it knows operator2. The trusted party is familiar with operator2, and instructs operator1 how to contact operator2 (an URL for operator2s webservice) and issues a token (json Web token) to vouche for operator1 when it contacts operator2s web service. In this example, the trusted party is going to provide payment on behalf of operator1. Therefore the trusted party places a credit on it's issued token, which is the max amount the trusted party is willing to pay.
Once the charging session is started, operator2 issues it's own token for operator1. In this example, operator1s customer ends the charging session unexpectedly. Operator1 uses the token issues by operator2 to active a stop charging request. Operator2s chargepoint stops charging, and a usage report is generated, which operator2 uses to bill the trusted party. The trusted party pays the bill (up to the max credit) and sends a bill to operator1. The billing and payment part is not supported by the protocol. It is up to the trusted party and the operators to find a suitable solution for this part.