________
**USER**

* Token: Joi.string().required()
* Email : Joi.string().email().required()
* Password: Joi.string().min(8).max(30).required()
* Firstname: Joi.string()
* Lastname: Joi.string()


________________
**CLE PUBLIQUE**

* public_key: Joi.string().min(66).required()