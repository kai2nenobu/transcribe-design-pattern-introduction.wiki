# Iterator

## 目的

コレクションオブジェクトの各要素の具体的なアクセス方法や走査方法を隠蔽したい。

## 問題

要素のアクセス方法や走査手順に依存したコードを直接クライアントに記述すると、要素のアクセス方法が変わった場合や走査手順が変わった場合にそれにあわせてクライアントのコードも変更する必要が出てくる。

## 解決策

要素のアクセス方法や走査手順を保持する役割を`Iterator`にもたせる。クライアントは`Iterator`に対して要素の取得や走査をおまかせできるので、クライアントコードが要素のアクセス方法、走査手順を意識する必要がなくなる。

## 構成要素と協調要素

## 因果関係

## 実装

## 一般的構造

```plantuml
@startuml
interface Aggregate {
    iterator()
}

class ConcreteAggregate {
    iterator()
}

interface Iterator {
    hasNext()
    next()
}

class ConcreteIterator {
    hasNext()
    next()
}

Aggregate -right-> Iterator : Creates
Aggregate <|.. ConcreteAggregate
Iterator <|.. ConcreteIterator
ConcreteAggregate <-o ConcreteIterator
@enduml
```


# 考察
