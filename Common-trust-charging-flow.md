# Common trust charging flow #
In order to start a charging session on an unfamiliar operator, a common trusted party is introduced.

If both of the operators trust the trusted party, then they'll be able to trust each other.

## Flow ##
![](https://raw.githubusercontent.com/ChargeTimeEU/electric-arc-standard/master/common_trust_charging-flow.jpg)

### Making contact ###
Operator1 (CPO) has a customer who wants to charge on a charge point of an unfamiliar operator (operator2/CPO2). Operator1 asks a trusted party (issuer) if it knows operator2. The trusted party is familiar with operator2, and instructs operator1 how to make contact (an URL for operator2s webservice) and issues a token (json Web token) to vouche for operator1. 

### Charging session ###
In this example, the trusted party is going to provide payment on behalf of operator1. Therefore the trusted party places a credit on its issued token, which is the max amount the trusted party is willing to pay.
Once the charging session is started, operator2 issues its own token for operator1. In this example, operator1s customer ends the charging session unexpectedly. Operator1 uses the token issues by operator2 to send a stop charging request. Operator2s chargepoint stops charging, and a usage report is generated, which operator2 uses to bill the trusted party.

### Billing and payment ###
Billing and payment is not supported by the protocol. It is up to the trusted party and the operators to find a suitable solution. For this example, the trusted party pays the bill (up to the max credit) and sends a bill to operator1.
An other way could be for the customer to pay the issuer directly with a credit card. The issuer would surely request that the customer pay up front, which would require that the customer to accept a payment amount, even before he knows the final cost. This would be the credit limit, and once the charge session is done, the exact amount (up till max credit) is charged on the customers credit card. This is standard procedure for online credit card payment.