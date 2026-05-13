# arXiv:1802.07242v1 [cs.DC] 20 Feb 2018

## Analysis of the XRP Ledger Consensus Protocol

### Brad Chase Ethan MacBrough

### Ripple Research

### {bchase,emacbrough}@ripple.com

### February 21, 2018

```
Abstract
The XRP Ledger Consensus Protocol is a previously developedcon-
sensus protocol powering the XRP Ledger. It is a low-latencyByzantine
agreement protocol, capable of reaching consensus withoutfull agreement
on which nodes are members of the network. We present a detailed expla-
nation of the algorithm and derive conditions for its safetyand liveness.
```
## 1 Introduction

```
The XRP Ledger is a distributed payment system enabling users to transfer
value seamlessly around the world. Operating within a distributed peer-to-peer
network, the XRP Ledger faces the same challenges as other digital currencies
in preventing double-spending of funds and ensuring network-wideconsensus on
the state of user accounts and balances. First proposed and then implemented
by Schwartz et al. [10], the algorithm underlying XRP solves these problems
using a Byzantine fault tolerant agreement protocol over collectively trusted
subnetworks, hereby referred to as the XRP Ledger ConsensusProtocol, or
XRP LCP for short.
Abstractly, the XRP Ledger network is a replicated state machine [9]. The
replicated state is the ledger maintained by each node in the networkand state
transitions correspond to transactions submitted by clients of the network. Once
nodes agree on sets of transactions to apply to the state, a transaction processing
protocol specifies deterministic rules for ordering transactions within each set
and how to apply transactions to generate the new ledger state. Thus, the role of
XRP LCP is only to make the network reach agreement on sets of transactions,
not on the content or outcome of those transactions. As long as nodes agree
on a transaction set, the transaction processing protocol guarantees that every
node generates a consistent ledger. As a Byzantine fault tolerantprotocol, XRP
LCP must operate even in the presence of faulty or malicious participants.
Byzantine fault tolerant consensus protocols have a rich history,but most
require preexisting agreement on the protocol participants [8, 3]. The distin-
guishing characteristic of XRP LCP is that it guarantees consistency with only
```

partial agreement on who participates, allowing a decentralized open network.
Compared to other decentralized consensus algorithms like proof-of-work [7] or
proof-of-stake [2], XRP LCP has since its inception provided lower transaction
latency and higher throughput for its users. However, without uniform agree-
ment on the network participants, users still need a way to determine whether
their choice of network peers will lead to a consistent network state. In this
setting, each user individually defines aunique node listorUNL, which is
the set of nodes whose messages it will listen to when making decisionsabout
the network state. It is the intersection of any pair of correct nodes’ UNLs that
determines network safety. As described in the original whitepaper [10], the
minimum overlap requirement was originally believed to be roughly 20% ofthe
UNL. An independent analysis later suggested the correct bound was instead
roughly>40% [1].
Given this confusion, our goal in this work is to give a clear and detailed
explanation of XRP LCP and derive the necessary conditions on UNL overlap
for consistency and liveness. We will not discuss the transactionalsemantics
of XRP’s ledger or XRP’s benefits as a digital currency, but instead view the
algorithm as a general consensus protocol. We re-evaluate the two prior overlap
results and provide a single corrected bound which is partway between the
bounds of [10] and [1]. We also show that under a more general fault model which
was not considered in the original whitepaper but is canonically used inthe
research literature, the minimum overlap is actually roughly>90% of the UNL.
Finally, we show that during the present stages of diversifying trusted network
operators [12], the XRP network is both safe and cannot become “stuck” making
no forward progress.
This research provides a definitive result about the safety of XRP Ledger in
its current state. However, to encourage greater flexibility in choosing UNLs in
the future, we would prefer an algorithm that gets closer to the original expected
overlap bounds. In a sibling paper [6], we present a novel alternativeconsensus
algorithm calledCobaltthat lowers the overlap bound to only>60% in the
general fault model, cannot get stuck inanynetwork that satisfies the overlap
bound, and has several other properties that make it suitable foreventually
replacing XRP LCP. This paper thus serves primarily to show that theXRP
Ledger is safe in the interim while transitioning to Cobalt, and the relatively
strict requirements on UNL configurations under XRP LCP should beviewed
in light of this planned transition.
Section 2 defines the network model and defines the consensus problem. Sec-
tion 3 is a detailed description of the Ripple consensus algorithm. In section 4,
we prove the network conditions needed to guarantee correctness of the algo-
rithm. Finally, section 5 concludes with a discussion of the results anddirections
for improvement.


## 2 Network Model and Problem Definition

LetPibe a node in the network with unique identifieri, such as a cryptographic
public key. Each nodePiis free to choose aunique node listUNLi, which is
the set of nodes (possibly including itself) whose messagesPiwill listen to as
part of the XRP LCP. The UNL represents a subset of the networkwhich, when
taken collectively, is trusted byPito not collude in an attempt to defraud the
network (see [10] for the motivation of this name). The UNLs give structure to
the network, with a node that is present in more UNLs implicitly having more
influence. An individual node has complete discretion in the choice of their
UNL, although we show in section 4 that minimum overlap with other UNLs
is necessary for consistency and liveness with other honest nodes. We do not
assume that trust is symmetric, so for instance there may be a nodePj∈UNLi
such thatPi∈/UNLj. Figure 1 shows an example trust network.
A node that is not crashed and behaves exactly according to the XRP LCP
specification is said to behonestorcorrect; we use the two terms inter-
changeably. Any node that does not behave according to protocol is said to
beByzantine. Byzantine behavior can include not responding to messages,
sending incorrect messages, and even sending different messagesto different
parties. In section 4, we initially consider a restriction on the adversary called
Byzantine accountability, which states that all nodes – even Byzantine ones

- cannot send different messages to different nodes. This was partof the original
whitepaper [10], which assumed such behavior in a peer-to-peer network could
be identified and corrected by honest nodes. However, due to asynchrony and
the possibility of honest nodes being temporarily partitioned, this assumption
is in practice tenuous at best. Thus the bulk of our results do not depend on
this assumption and we will clearly state when it is assumed.
    For any nodePi, we denoteni=|UNLi|and define thequorum, denoted
qi, a parameter which roughly specifies the minimum number of agreeingnodes
inUNLithatPineeds to hear from to commit to a decision. Each node setsqi
to be 80% of its UNL size, or, more exactly,qi=⌈ 0. 8 ni⌉. We assume at most
ti 6 ni−qinodes inUNLimay be Byzantine faulty.
    LetLrepresent a ledger, which is the shared state of the system and includes
account settings, balances, order books, etc. Two ledgersL, L′are the same if
they represent the same ordered history of transactions starting from the unique
genesis ledger. Each ledger also has sequence numberseq(L) that is one greater
than its parent ledger’s sequence number. The genesis ledger hasseq(L) = 1.
A ledgerLis created by applying a sequence of transactionsT= [x 0 , x 1 ,.. .]
to its parentparent(L) according to the protocol rules. Two ledgers may have
the same parent ledger and sequence number, but differ because they applied
different transactions. Note though that the protocol specifiesthat every set of
transactions has a deterministic ordering, so it is not possible for two correct
nodes to apply the same transactions but in a different order.
    The nodes communicate over a peer-to-peer network which has noprescribed
relation with the UNL structure. We simply assume that for every nodePiand
every nodePj∈UNLi, there is a reliable authenticated channel forPito receive


```
a
```
```
c
```
```
b
```
```
e
```
```
d
```
```
g
```
```
f
```
```
i
```
```
h
```
```
j
```
Figure 1: Example trust graph. The highlighted edges represent the UNL of
nodePi.

messages fromPj. To implement such an authenticated channel, all messages
are cryptographically signed and verified by receivers. Each node uses a single
communication primitivebroadcast, which when called from nodePjsends
the same message to all nodesPifor whichPj ∈UNLi. In the algorithms
presented in appendix A, we use a correspondingreceiveprimitive which is
called asynchronously upon the receipt of a broadcast message.
The outcome of XRP LCP is for a node tofully validateledgers. A fully
validated ledger is irrevocable and authoritative, and reflects transactions sub-
mitted by network clients and accepted by the consensus algorithm. Fully vali-
dating a ledger also fully validates all of its ancestors. In this context, aforkis
a situation in which two honest nodes fully validate contradictory ledgers, i.e.,
different ledgers with the same sequence number. The network is said to be
fork-safeif it can never fork with a tolerated configuration of Byzantine nodes.
Although XRP LCP is typically defined in terms of the fully validated chain
of ledgers, since each ledger in the chain represents a deterministically-ordered
sequence of transactions it also can be considered as anatomic broadcastpro-
tocol with batching of transactions for efficiency. Formally, an atomic broadcast
protocol is an algorithm in which a set ofclients, arbitrarily many of which may
be Byzantine faulty, can broadcasttransactions, and each node canaccept
some of those transactions according to the following properties:

1. ABC-Agreement: If a correct node accepts a transaction intoa ledger,
    then eventually all correct nodes accept the transaction into a ledger.


2. ABC-Linearizability: If a correct node accepts transactionxbefore trans-
    actionx′, then all correct nodes accept transactionxbeforex′.
3. ABC-Censorship-Resilience: If a correct client broadcasts a valid transac-
    tionxto all correct nodes,xwill eventually be accepted by all nodes.
An atomic broadcast algorithm is in particular a variant of consensus[4].
Note that Censorship Resilience is the formalized definition of forward progress.
In practice, the peer-to-peer network weakens the requirement that clients sub-
mit their transaction to all correct nodes, since correct nodes willecho a sub-
mitted transaction to each other, flooding the network until every node receives
it.
In order to evaluate the correctness of XRP LCP, we model the peer-to-
peer network as if it were controlled by anetwork adversarythat can behave
arbitrarily. The adversary is controls the delivery order of all messages, as well
as at mosttinodes inUNLifor any correct nodePi. We assume though that
the adversary is computationally bounded; in particular, it is unable to break
generally accepted cryptographic protocols. The identities of Byzantine nodes
are unknown in advance by honest nodes in the network.
Since atomic broadcast is a variant of consensus, by the FLP result[5] we
cannot guarantee forward progress in the presence of arbitrary asynchrony and
faulty nodes. Instead, we assume a form of “weak asynchrony”:safety should
hold under arbitrary asynchrony, but censorship resilience is only guaranteed to
hold under the assumption that the network is eventuallycivil, meaning that
messages are delivered within some protocol-specified maximum delaybound
and no nodes are faulty.
In order to help enforce the bounded delay in the XRP ledger implemen-
tation, several heuristics are used to identify lagging nodes, prevent excessive
flooding of messages and route traffic through the network. Protocol parameters
also define maximum delays on different trusted messages in an attempt to aid
liveness. Although we ignore these details to simplify the presentation below, we
stress that they are important practical considerations in the actual implemen-
tation and control the real world performance of the algorithm. The fact that
XRP LCP is only weakly asynchronous and its performance depends on these
parameters is a limitation of the algorithm. Cobalt, the proposed alternative
algorithm to XRP LCP, does not have these limitations. It uses cryptographic
randomness to evade the FLP result and guarantees forward progress even with
the maximal number of tolerated faulty nodes and unbounded asynchrony [6].
Table 1 summarizes our notation, including some that will be explained in
subsequent sections.

## 3 The XRP Ledger Consensus Protocol

The XRP Ledger Consensus Protocol consists of three primary components:

- Deliberation, in which nodes iteratively propose a transaction set to
    apply to a prior ledger, based on proposals received from other trusted


```
Pi A node in the network
UNLi The unique node list (UNL) selected byPi
ni, qi, ti The size, validation quorum and maximum
Byzantine faults ofUNLi
L A ledger
seq(L) Sequence number of ledgerL
Lˆ Fully validated ledger with largest sequence
number (the fully validated tip ledger)
L ̃ Current working ledger of deliberation
T={x 0 , x 1 ,.. .} A set of transactions
PT,r,L,i NodePi’sr-th deliberation proposal of
transactionsTto apply toL
VL,i NodePi’s validation of ledgerL
supptip(L),suppbranch(L) Tip and branch support of a ledgerL
uncommitted(s) Uncommitted support at sequence numbers
φ(L, L′) Ordering function that is 1 ifL > L′(by hash)
and 0 otherwise
```
```
Table 1: Summary of notation
```
```
nodes. When a node believes enough proposals agree, it applies the corre-
sponding transactions to the prior ledger according to the ledger protocol
rules. It then issues a validation for the generated ledger.
```
- Validation, in which nodes decide whether to fully validate a ledger,
    based on the validations issued by trusted nodes. Once a quorum ofval-
    idations for the same ledger is reached, that ledger and its ancestors are
    deemed fully validated and its state is authoritative and irrevocable.
- Preferred Branch, in which nodes determine the preferred working
    branch of ledger history. In times of asynchrony, network difficulty, or
    Byzantine failure, nodes may not initially validate the same ledger for a
    given sequence number. In order to make forward progress and fully vali-
    date later ledgers, nodes use the ledger ancestry of trusted validations to
    resume deliberating on the network’s preferred ledger.

In short, for each sequence numbers, each peerPiissues a validationVL,i
for the ledgerLwiths=seq(L) that it expects will be fully validated by
validation. Under civil executions, the deliberation process makes ithighly
likely the validated ledger will match the ledger validated by its trustedpeers.
In cases when the network is not working normally, preferred branch ensures
peers select a common branch such that nodes will later fully validatethe same
ledgerL′withseq(L′)> s. This two-step sequence of deliberation and validation
is similar to the proof of stake finality gadget recently introduced byButerin and
Griffith [2]. Indeed, the preferred branch protocol shares a common principle
with the GHOST rule of Sompolinsky and Zohar [11].


```
Lˆ L ̃ apply(T,L ̃)
```
#### L′

```
Validation Preferred Branch Deliberation
```
```
seq(L) s s+ 1 s+ 2 s+ 3
```
Figure 2: Components of XRP LCP. Each rounded rectangle is a ledger with
an arrow pointing to its parent.

Figure 2 is a schematic view of ledger history and shows how these compo-
nents interact to advance the ledger state from the perspectiveof a single node.
Time flows to the right, with the two grey ledgers on the left defining the fully
validated and authoritative ledger chain with tip ledgerLˆ. The dashed ledger
on the right represents the deliberation frontier, in which the nodeis currently
negotiating with its trusted nodes on which transactions to apply towards the
next ledger. The unfilled ledgers represent two conflicting ledgersL, L ̃ ′that have
been validated by different nodes, but which have not received a quorum to fully
validate. In this schematic, preferred branch determined the upper ledgerL ̃is
most likely to be fully validated, so that is the working parent ledger for this
node’s active deliberation round.

### 3.1 Deliberation

Deliberation is the component of Ripple consensus in which nodes attempt to
agree on the set of transactions to apply towards ledgers they validate. Clients
submit transactions to one or more nodes in the network, who in turn broadcast
the transaction to the rest of the network. Each node maintains aset of these
pending transactions that have not been included in a ledger. Starting from
this set, a node iteratively proposes new transaction sets based on the support
of individual transactions among the sets proposed by nodes in its UNL. Each
proposalPT,r,L,iis a tuple of

- T, the proposing node’s current guess of the consensus transaction set.
- r, the round number of this proposal relative to the other proposals from
    Pibased on prior ledgerL.
- L, the prior ledger these transactions will apply to.


```
start update update update
```
```
P 0 ,i P 1 ,i P 2 ,i
```
```
P 0 ,k
```
```
P 0 ,j
```
```
P 1 ,k
```
```
P 1 ,j P 2 ,j
```
```
apply Vi
```
Figure 3: Overview of deliberation from the perspective ofPi. The diamonds are
proposals or validations, with all but the deliberation round and nodeidentifier
subscripts removed for brevity.

- i, the identifier of the nodePithat broadcasts this proposal.

When enough nodes in its UNL propose the same transaction set, a node issues
a validation based on that set and begins the next round of deliberation.
Figure 3 is a high-level overview of deliberation, presented formally inalgo-
rithm 1. A node initially callsstartto begin a new deliberation round and
propose its initial view of the consensus transactions. It asynchronously pro-
cesses new proposals from trusted nodes, maintaining the set of most recent
proposals from each. Proposals are only considered if they are forthe same
prior ledgerL ̃. The node regularlyupdates its proposed consensus transaction
set in response to newly received node proposals, only including transactions
present in at leastthreshold(r) of the most recently received proposals from its
trusted nodes. The threshold starts as a simple majority of the nodes in the
UNL, but ratchets up as deliberation rounds proceed. This ensures slow nodes
can’t prevent consensus converging. In the XRP Ledger implementation, the
threshold goes 0. 5 → 0. 65 → 0. 70 → 0 .95 asrincreases. Each nodePideclares
consensus reached when it sees the quorumqiof its trusted nodes agree on the
transaction set. It then applies the consensus transactions to generate the next
ledgerL, broadcasts its validationVL,iand begins a new round of deliberation.
It is important to note that a node may only validate one ledger with a given
sequence number. In fact, the invariant is for nodePito only issue a validation
VL,ifor a ledgerLifseq(L) is greater than that of any ledger previously validated
byPi. Thus if during deliberation, a node determines it is not working on the
preferred branch, it will switch to work on the preferred ledger but will not issue
a validation until it has caught back up to the sequence number it wason before
switching.
In the XRP Ledger implementation of deliberation, protocol timing param-


eters determine the synchronization requirements of node proposals and con-
ditions for ending deliberation. Additional waiting periods between phases of
deliberation balance the throughput and latency of transaction processing as
well as the network overhead of broadcasting proposals and transaction sets.
There are also protocol rules that determine which transactions are in the ini-
tial proposal and how transactions that failed to be included are retried in
subsequent deliberations. Although this deviates from the abstract algorithm
presented in this paper, we believe the changes only obscure the presentation of
the algorithm and can be viewed as an optimization for increasing transaction
throughput. Most importantly, the safety and liveness results in section 4 do
not depend on these details of deliberation.

### 3.2 Validation

Validation is the simplest of the three components and is summarized inalgo-
rithm 2. Nodes in the network simply listen for validations from trusted nodes.
If a nodePisees a quorumqiof validations for a ledgerL, then it sets the new
fully validated tip ledgerLˆtoL.

### 3.3 Preferred Branch

Validators normally validate a simple chain of ledgers, e.g.LA→LB→LC.. ..
However, during times of asynchrony, network difficulty, or temporary Byzantine
failure during deliberation, not all correct nodes may end up receiving enough
validations for any individual ledger to fully validate. When presentedwith con-
flicting ledgers, preferred branch is the strategy which determines the preferred
chain of ledgers to switch to in order to continue making forward progress. It
is based on the shared ancestry of the most recent validated ledgers,lastV als,
and the following quantities:

1. Thetip supportof a ledgerL, which is the number of trusted nodes
    whose most recent validated ledger isL,
       supptip(L) =|{VL′,i∈lastV als:L=L′}|. (1)
2. Thebranch supportof a ledgerL, which is the number of trusted nodes
    whose most recently validated ledger is eitherLor is descended fromL,
       suppbranch(L) =supptip(L) +|{VL′,i∈lastV als:L∈ancestors(L′)}|,
          (2)
    whereancestors(L′) is the set of ancestors ofL′, i.e. the parent, grand-
    parent, great-grandparent, etc., all the way back to the genesis ledger.
3. Theuncommitted supporton a sequence numbers, which is the num-
    ber of trusted nodes whose most recent validated ledger is for a ledger
    with either sequence lower thansor with sequence lower than that of the
    largest ledgerLvalidation that we personally have broadcasted:

```
uncommitted(s) =|{VL′,i∈lastV als:seq(L′)<max(s,seq(L)). (3)
```

#### LA:

#### (0, 5 ,0)

#### LB:

#### (1, 3 ,0)

#### LD :

#### (1, 2 ,1)

#### LE:

#### (1, 1 ,4)

#### LC:

#### (0, 2 ,0)

#### LF:

#### (2, 2 ,1)

Figure 4: Ledger ancestry annotated with tuple of supptip,suppbranch, and
uncommitted) from the perspective of the node that last validatedLF. Ledger
LDis preferred.

Figure 4 shows a motivating example, where each ledger is annotatedwith
the tuple of (supptip,suppbranch,uncommitted) from the perspective of a node
that last validatedLF. There are 5 trusted nodes, two that last validated
LFand one each validatingLB,LDandLE. The preferred branch strategy
determines thatLDis preferred.
The preferred branch protocol is provided in Algorithm 3. Intuitively, the
idea is for each node to be conservative and only switch to a differentbranch
when it knows enough nodes have committed to that chain of ledgerssuch that
an alternative chain cannot have more support. The preferred ledger is found
by walking the ancestry tree, starting from the ledgerLthat is the common
ancestor ledger of the most recently validated ledgers. We then select the child
ledgerL′∈children(L) with highestsuppbranch(L′), that would still have the
most support even if alluncommitted(seq(L′)) picked a conflicting sibling ledger.
If we cannot select a child ofLsatisfying this requirement, thenLis the preferred
ledger. If we can find a preferred childL′, then we repeat the process on the
children ofL′. In order to ensure a total ordering on ledgers and break ties
between sibling ledgers, we rely on a functionφ(L′, L′′), which is 1 if the hash
ofL′> L′′and is 0 otherwise. If the ledger found is an ancestor of our current
working ledgerL ̃, we keepL ̃is the preferred ledger, since we do not yet know
we are on the wrong branch.
Note that in cases of extreme asynchrony, a branch may only be initially
supported by a single node when it becomes preferred. That meansother nodes
must verify the protocol invariants of that ledger before switching to deliberate
on it.

## 4 Analysis

Having described the XRP LCP from a protocol perspective, we nowformally
prove results about its safety and liveness.


### 4.1 Safety

In this section we will prove conditions on the network configurationthat guar-
antee different nodes running the XRP LCP will remain consistent.
In the following analysis, we find it convenient to assume that fully validating
a ledgerdoes notfully validate its ancestors. As we will find, it turns that it may
be possible in some configurations for two nodes to fully validate contradictory
ledgers with different sequence numbers even if fully validating contradictory
ledgers with the same sequence number is impossible. The former is just as
problematic as the latter, but we find it convenient to separate outthe two
failure types and prove conditions preventing them separately.
For the initial analysis, we make a simplifying assumption. Later in the paper
we will reanalyze the problem without these assumptions. The assumption
we make is that a Byzantine faulty node cannot convince two honestnodes
that it validated different ledgers. This assumption was used in the original
whitepaper [10] and is rationalized by the idea that all communication isdone
through generic multicast over a peer-to-peer network, so thatthe “echoes”
of two contradictory messages would be noticed in time for the message to be
ignored, since the messages are signed. Unfortunately this assumption does not
hold in a fully asynchronous network, since a network partition couldsegregate
the contradictory messages long enough for damage to occur. Wecall this
assumptionByzantine accountability, and will always reference when we are
using it as an assumption.
Assuming Byzantine accountability holds, we now analyze when it is possible
for two nodes to fully validate different ledgers in a single round of consensus.
Modifying the notation slightly, the condition suggested in the whitepaper [10]
was that two nodesPi,Pjcannot fully validate conflicting ledgers if

```
|UNLi∩UNLj|>max{ni−qi, nj−qj}.
```
With quorums of 80% as suggested, this condition is more easily identified with
the actual condition given in the whitepaper,

```
|UNLi∩UNLj|> 0 .2 max{ni, nj}.
```
In a later independent analysis, Armknecht et al. [1] showed that this condi-
tion is incorrect. They instead suggest thatPi,Pjcannot fully validate different
ledgers ifand only if

```
|UNLi∩UNLj|>2 max{ni−qi, nj−qj}.
```
It is true that if the above condition holds thenPiandPjcannot fully validate
different ledgers. However, the converse is not true as the following proposition
shows.

Proposition 1.Assuming Byzantine accountability, two honest nodesPi,Pj
cannot fully validate different ledgers with the same sequence number iff

```
|UNLi∩UNLj|> ni−qi+nj−qj.
```

Note that 2 max{ni−qi, nj−qj}>ni−qi+nj−qj, butni−qi+nj−qj
is strictly smaller wheneverni−qi 6 =nj−qj. Thus the condition suggested by
Armknecht et al. is sufficient but not necessary.

Proof of proposition 1.We first prove sufficiency. SupposePifully validates the
ledgerLand|UNLi∩UNLj|> ni−qi+nj−qj.
LetSbe the set of nodes inUNLithat validatedL. SincePifully validated
L,|S|>qi. By Byzantine accountability, every node inS∩UNLj could not
have sent a validation toPj for any ledgerL′ 6 =L. Thus it suffices to show
that|S∩UNLj|> nj−qj, since then there cannot be any ledgerL′ 6 =Lwith
qjsupport inUNLj.
By the overlap hypothesis, we have

```
|S∩UNLj|=|S|−|S\UNLj|
>|S|−|UNLi\UNLj|
=|S|−(|UNLi|−|UNLi∩UNLj|)
>|S|−(ni−(ni−qi+nj−qj))
>qi−(ni−(ni−qi+nj−qj))
=nj−qj.
```
For necessity, first suppose|UNLi∩UNLj| 6 nj−qj. Then all the nodes in
UNLican validateL, while all the nodes inUNLj\UNLivalidateL′, and by
assumption|UNLj\UNLi|>qjsoPjfully validatesL′whilePifully validates
L.
Now suppose|UNLi∩UNLj| 6 ni−qi+nj−qjand|UNLi∩UNLj|> nj−qj.
Then

```
|UNLi\UNLj|=|UNLi|−|UNLi∩UNLj|
>ni−(ni−qi+nj−qj)
=qi+qj−nj.
```
Thus if all nodes inUNLi\UNLjvalidateLandnj−qjnodes inUNLi∩UNLj
also validateL(which is possible since|UNLi∩UNLj|> nj−qjby assumption),
thenPiwill receive (qi+qj−nj) + (nj−qj) =qivalidations forLand fully
validateL. Meanwhile, if all the other nodes inUNLjvalidateL′, then since
onlynj−qjnodes inUNLjvalidatedL,nj−(nj−qj) =qjnodes will validate
L′, soPjwill fully validateL′.

Assuming a quorum of 80%, these overlap conditions may be summarized
as follows:

- Schwartz et al.: Every pair of nodes needs an overlap of 20% themaximum
    size of their respective UNLs.
- Armknecht et al.: Every pair of nodes needs an overlap of 41% themaxi-
    mumsize of their respective UNLs.


- Actual condition: Every pair of nodes needs an overlap of 41% of the
    averagesize of their respective UNLs.
For the remainder of the paper we will no longer assume Byzantine account-
ability. In a live network, one would prefer absolute safety rather than relying
on brittle heuristics that suggest it is unlikely that a Byzantine node could send
conflicting messages to different nodes without getting caught. Thus we follow
the research convention and assume that Byzantine nodes can send arbitrary
messages to arbitrary nodes.
For any pair of nodesPiandPj, letOi,j =|UNLi∩UNLj|and letti,j =
min{ti, tj,Oi,j}. ti,j is the maximum number of allowed Byzantine faults in
UNLi∩UNLj, assuming that there are at mosttifaults inUNLiand at mosttj
faults inUNLj.
The following lemma will be useful throughout the paper.

Lemma 2. If an honest nodePiseesmvalidations for the ledgerLwith
seq(L) =s, then for any other honest nodePj, there are at leastOi,j+m−ni−ti,j
honest nodes inUNLj that validatedL. Furthermore, there can be exactly
Oi,j+m−ni−ti,jhonest nodes inUNLjthat validatedL.

Corollary 3. If an honest nodePiseesmvalidations for the ledgerLwith
seq(L) =s, thenPjcan see at mostni+nj−Oi,j−m+ti,jvalidations for
any contradictory ledgerL′withseq(L′) =s. Furthermore, it is possible forPj
to see exactlyni+nj−Oi,j−m+ti,jvalidations for a contradictory ledgerL′
with sequence numbers.

Proof.If an honest node validatesL, thenPjcannot receive a validation for any
contradictory ledgerL′from it. By lemma 2, there are at leastOi,j+m−ni−ti,j
honest nodes that validateL. If every other node inUNLjsends a validation to
Pjfor some contradictory ledgerL′, thenPjcan receive up to (and including,
by the secondary clause of lemma 2)

```
nj−(Oi,j+m−ni−ti,j) =ni+nj−Oi,j−m+ti,j
```
validations forL′withseq(L′) =s.

Note that corollary 3 does not preclude the possibility thatPjwill see more
thanni+nj−Oi,j−m+ti,jvalidations for a contradictory ledger with a larger
sequence number thans. Indeed, without assuming totality, it turns out that
such an occurrence is possible, which forces the algorithm to use much tighter
safety margins.

Proof of lemma 2.The proof is similar to the proof of proposition 1.
SupposePiseesmvalidations forL. Again lettingSbe the set of nodes in
UNLithat sent validations toPiforL, then

```
|S∩UNLj|=|S|−|S\UNLj|
>|S|−|UNLi\UNLj|
=|S|−(ni−Oi,j)
=m−ni+Oi,j.
```

There could beti,jByzantine nodes inS∩UNLjthat sendPja validation
for something other thanL, so at leastm−ni+Oi,j−ti,jhonestnodes validated
L.
For the second point, assume that every node inUNLi\UNLjvalidatesL,
ti,jByzantine nodes inUNLi∩UNLjsend a validation forLtoPiandL′toPj.
Then there are exactlym−ni+Oi,j−ti,jhonest nodes inUNLi∩UNLjthat
send a validation forLtoPj. Since every node inUNLj\UNLican validate
some ledger other thanL, there can be exactlym−ni+Oi,j−ti,jhonest nodes
inUNLjthat send a validation forLtoPj.

Proposition 4.Pifully validating some ledgerLwithseq(L) =simplies that
Pjcannot fully validate any contradictory ledger with the same sequence number
siffOi,j>(ni−qi) + (nj−qj) +ti,j.

Proof.By lettingm=qi, corollary 3 tells us thatPifully validatingLimplies
thatPjcan see at mostni+nj−Oi,j−qi+ti,jvalidations for any contradictory
ledger with sequence numbers.
Thus if

```
qj> ni+nj−Oi,j−qi+ti,j
Oi,j> ni−qi+nj−qj+ti,j
```
thenPjcannot fully validate any contradictory ledger with seqeuence number
s.
For necessity, ifOi,j 6 (ni−qi) + (nj−qj) +ti,j, then the second clause of
corollary 3 implies thatPjcan see exactly

```
ni+nj−Oi,j−qi+ti,j>ni+nj−((ni−qi) + (nj−qj) +ti,j)−qi+ti,j
=qj
```
validations for a contradictory ledgerL′, allowingPjto fully validateL′.

Once again assuming 80% quorums and 20% fault tolerance as in the
whitepaper, this overlap condition can be summarized as requiring roughly 61%
UNL overlaps.
To see why the overlap hypothesis in proposition 4 does not guarantee full
safety, note that it is possible for a node to exit from deliberation for sequences
and then be unable to fully validate any ledger with sequences, as the following
example shows.

Example 5.

Consider a complete network with 10 nodes. LetXdenote the first 5 nodes
andYdenote the other 5 nodes. As shown in figure 5, suppose all the nodes inX
begin deliberation proposing the transaction setT={x 0 , x 1 }and all the nodes
inY begin deliberation proposing the setT′={x 0 }. Thus for a transaction
threshold ofτ, receivingτproposals forTwill cause an honest node to propose


#### X Y

#### Z

#### Z′

#### 1 2 3 4 5 6 7 8 9 10

#### T T T T T T′ T′ T′ T′ T′

```
x 0 : 100%
x 1 : 50%
```
```
x 0 : 100%
x 1 : 40%
```
```
Round,threshold
r− 1 ,50%
```
#### T T T T T T′ T′ T′ T′ T′

```
x 0 : 100%
x 1 : 50%
```
```
x 0 : 100%
r,50% x 1 : 50%
```
#### T T T T T T T T T T

```
x 0 : 100%
x 1 : 50%
```
```
x 0 : 100%
r+ 1,65% x 1 : 60%
```
```
T′ T′ T′ T′ T′ T′ T′ T′ T′ T′
```
```
r+ 2,65%
```
Figure 5: Schematic of example 5. The two node groupsXandY begin by
proposingT ={x 0 , x 1 }andT′ ={x 0 }respectively. The left (right) boxes
reflect proposals seen by node 1 (10) and are representive of all nodes in group
X(Y). Gray arrows indicate proposals that were received in time to calculate
the thresholds for a given round. Note that in roundr−1, the proposal from
node 5 was not received by nodes inY. The two partitionsZandZ′are
represented by the dashed boxes. Note that all nodes share thesame single
UNL.


T, while receiving less thatτproposals forTbutτproposals for eitherTorT′
will cause an honest node to proposeT′, sinceT∩T′=T′.
Letrbe such that the transaction threshold is 50% in deliberation round
rand 65% in roundr+ 1. By the ratcheting threshold protocol described in
subsection 3.1, such anrexists. During the firstr−1 rounds, the nodes inX
receive all the proposals, while the nodes inY receive all the proposals except
for one proposal from a node inX. Since the nodes inXproposeTwhile the
nodes inYproposeT′, the nodes inXcontinue proposingT, while the nodes in
Yonly receive 4 proposals forTand continue proposingT′by the assumptions
onTandT′.
Now in roundr all nodes receive all proposals. This causes all nodes to
proposeTin roundr+ 1. But in roundr+ 1, a network failure causes none
of the nodes to receive anyone else’s proposals. Based on the mostrecently
received deliberation proposals, everyone assumes that all the other nodes are
still proposing what they proposed in the previous round. Thus thenodes inX
see only 5 proposals forTwhile the nodes inYsee only 6 proposals forT(since
they of course receive their own updated proposals). No one sees65% support
forx 1 , but everyone sees 100% support forx 0 , so everyone proposesT′in round
r+ 2.
Now pick an arbitrary partition of the network into two sets,ZandZ′. The
nodes inZreceive all the proposals from roundr+ 1 but none of the proposals
from roundr+2. Thus they see 100% support forTand validateT. Meanwhile
the nodes inZ′receive all the proposals from roundk+ 2, see 100% support
forT′, and validateT′. Thus we can exit from deliberation with two arbitrary
subsets validating different ledgers. In this case if|Z|>2 and|Z′|>2, then
none of the nodes will fully validate a ledger during this consensus round.

Because of examples like example 5, we therefore make the broad assumption
that deliberation can terminate with an arbitrary result. In practice, this may
require a significantly degraded network, but is nonetheless a realrisk. From
a theoretical perspective, deliberation is therefore completely irrelevant; it is
purely an optimization that makes it so that during civil executions most nodes
will go into validation with the same ledger, allowing every node to fully validate
usually, and it could be removed without fundamentally changing the protocol.
Thus we shift our focus towards validation without making any assumptions
about the result of deliberation. We need to prove that if any node fully validates
a ledgerL, then it is never possible for a node to fully validate a ledgerL′such
thatseq(L′)>seq(L) andL′is not a descendant ofL. The following lemma
provides the route for guaranteeing this.

Lemma 6.If for every nodePi, there are more thanni/ 2 honest nodes inUNLi
that submit a validation for some ledgerLwithseq(L), then for every nodePi
more thanni/ 2 honest nodes inUNLiwillalwayssubmit validations for ledgers
descended fromL.

Proof.We prove this by contradiction. If the lemma is not true, then underthe
lemma’s hypotheses there must be some honest node which submits avalidation


forLand also eventually submits a validation for some ledgerL′withseq(L′)>
seq(L) andL′not descended fromL. Since correct nodes can only submit new
validations for ledgers with sequence strictly greater than any ledger they have
previously submitted a validation for, such a node must submit its validation for
L′afterhaving submitted its validation forL. Thus letPibe the honest node
that submitted a validation forLand later is the first to submit a validation
for a ledgerL′not descended fromL.
The only way forPito later submit a validation for a ledger off of theL
branch is if it runs the preferred branch algorithm and sees a ledgeroff theL
branch as preferred. For a givens 6 seq(L), letparent(s, L) denote the ancestor
ofLwith sequences. SincePisubmitted a validation forLby assumption, it
considers all validations for ledgers with sequence belowseq(L) as uncommitted
in the preferred branch protocol. But sincePiis assumed to be the first to
switch away from theLbranch, more thanni/2 nodes inUNLicannot have
sent out a validation for any ledgerL′withseq(L′)>sandL′not descended
fromL. Thus for everys 6 seq(L),Pisees a majority of nodes inUNLias being
either uncommitted support atsor branch support forparent(s, L). In other
words, for alls 6 seq(L),

```
suppbranch(parent(s, L))> ni/ 2 −uncommitted(s).
```
For a givens <seq(L), supposeparent(s, L) is the current base ledger in the
loop on line 10 of Algorithm 3. Then eitherC[0] =parent(s+ 1, L) or there is
someL′ 6 =parent(s+ 1, L) withparent(L′) =parent(s, L) andC[0] =L′. In the
latter case, the branch support forC[1] must be at least equal to the branch
support forparent(s+ 1, L) (breaking ties withφ) by definition of the ordering
ofC. Further, the branch support forC[0] must be less thanni/2. Thus in line
16,

```
∆ =suppbranch(C[0])−suppbranch(C[1]) +φ(C[0], C[1])
6 suppbranch(C[0])−suppbranch(parent(s+ 1, L)) + 1
< ni/ 2 −suppbranch(parent(s+ 1, L)) + 1
< ni/ 2 −(ni/ 2 −uncommitted(s+ 1)) + 1
6 uncommitted(s+ 1) + 1,
```
so the condition ∆>uncommitted(s+ 1) is always false. Thus in the latter case
Piseesparent(s, L) as the preferred ledger. In the former case,Pieither sees
parent(s+ 1, L) as the preferred ledger or continues the loop withparent(s+
1 , L) as the base ledger. By induction,Piis guaranteed to see some ledger on
theLbranch as preferred, soPicannot leave theLbranch, contradicting our
assumption aboutPi.

If more thanni/2 honest nodes inUNLionly ever validate descendants of
L, then certainlyPicannot fully validate a ledger that doesn’t descend fromL,
since otherwise there would beqi> ni/2 nodes that sent validations for some
ledgerL′with sequence numbers′thatdoesn’tdescend fromL. Thus we can


show that consensus is safe if we can guarantee that if any honestnode fully
validates a ledgerLwith sequence numbers, then for every nodePi, more than
ni/2 honest nodes inUNLimust have validatedL. The following proposition
gives the overlap condition guaranteeing this property.

Proposition 7.Given two honest nodesPi,Pj,Pifully validating a ledgerL
withseq(L) =simplies that there are more thannj/ 2 honest nodes inUNLj
which validatedLiffOi,j> nj/2 +ni−qi+ti,j.

Proof.The proof is directly analogous to the proof of proposition 4, except
rather than bounding the formula byqjwe bound it bynj/2.

Theorem 8.XRP LCP guarantees fork safety ifOi,j> nj/2 +ni−qi+ti,jfor
every pair of nodesPi,Pj.

Note that although proposition 7 is an iff statement, the overlap condition
in theorem 8 is only sufficient but not necessary for XRP LCP safety. This
is because lemma 6 is not an iff statement. Further, there may be some vali-
dation configurations that cannot come out of deliberation, breaking our broad
assumption that anything can come out of deliberation. However, itis the weak-
est condition that can be expressed purely as a bound on the size ofoverlaps.
Once again assuming 80% quorums and 20% faults, the overlap condition
in theorem 8 can be summarized as requiring roughly>90% UNL overlaps.
Although quite a narrow margin (and certainly far more narrow thanoriginally
expected), this does still allow a small amount of variation, which is very impor-
tant for the XRP Ledger network’s transition to a recommended UNL comprised
of independent entities. Having some flexibility in the UNLs is importantboth
for after the diversification of trusted operators (as one can never guarantee
total agreement on participants when the participants are independent entities)
and also during the diversification process (if tiny disagreements during changes
to the UNL list could cause a fork, then diversification would always betoo
risky to execute).

### 4.2 Liveness

Now that we have a concrete metric of when it is impossible for the network to
fork, we would like to know when it makes forward progress. If a live network
stops making forward progress, that is almost as damaging as forking, since
businesses might be relying on being able to make transfers on time. Unfortu-
nately, by the FLP result [5] it is impossible to guarantee forward progress in a
fully asynchronous network.
In the absence of being able to prove that the network always makes forward
progress, we would like to at least be able to prove that the networkcannot get
“stuck”. In other words, that the network cannot get into a state in which some
honest nodes can never fully validate a new ledger.
Unfortunately, it is very difficult in general to guarantee forward progress
with XRP LCP. The following example shows that it is possible to get stuck
even with 99% UNL overlaps and no Byzantine faults.


#### X Y

#### 1 2 3... 51 52... 100 101 102

#### L L L

#### ...

#### L L′

#### ...

```
L′ L′ L′
```
Figure 6: Example of stuck network with 99% UNL overlap and no Byzantine
faults.

Example 9.

Consider a network of 102 peers drawin in figure 6. There are two UNLs,
the redX={P 1 ,P 2 ,... ,P 101 }and blueY={P 2 ,P 3 ,... ,P 102 }. Peers 1− 51
useXand peers 52−102 useY. There are two ledgers,LandL′. The nodes
listening toXall validate a descendant ofL, while the nodes listening toYall
validate a descendant ofL′. Since 51> 0. 5 |X|nodes inXvalidate a descendant
ofL. Thus according to the preferred branch protocol all, the nodeslistening
toXcannot switch branch toL′. Similarly, since 51> 0. 5 |Y|nodes inY all
validate a descendant ofL, the nodes listening toY cannot switch branch to
L′. The network cannot ever rejoin without manual intervention.

As of the time this paper was written, the recommended XRP trust model
has all nodes listening to either a single UNL consisting of 5 nodes, or aUNL
consisting of those 5 nodes plus one extra node (typically the extranode is one-
self; nodes that listen to these extended UNLs are thus called ”leaves”, since
they branch off slightly from the core network). The short-term plan for de-
centralization involves expanding to a larger, but still agreed-upon, single UNL
and diversifying the node operators. Losing forward progress while adjusting
to a new node list is not a huge problem (since as soon as everyone agrees on
the node list again forward progress will resume, and the previous section guar-
antees for “small” changes it will not fork during the interim); thus we could
at least get a positive result by proving that the network cannot get stuck in a
complete graph with leaves.
The following lemma simplifies the problem to only needing to verify that
complete networks cannot get stuck.

Lemma 10.SupposeN is a closed subset of the network (i.e., the UNL of
every node inNis contained inN, so that from the perspective of the nodes
inside ofN,Nis the entire network) which cannot get stuck and cannot fork.
SupposePiis a node not inNsuch thatUNLi={Pi}∪N′, whereN′⊆Nand
|N′|>qi. ThenN∪{Pi}cannot get stuck either.

Proof.SinceNcannot get stuck, it is always true that all the nodes inNwill
eventually fully validate a new ledger. SinceNcannot fork, all the nodes inN


can only fully validate the same ledger, so eventually there is some ledgerLthat
gets fully validated by every node inN. Thus every node inNwill validateL,
and since|UNLi∩N|=|N′|>qi,Pican fully validateLas well. Thus it is
always true thatPiwill eventually fully validate a new ledger, soPicannot get
stuck.

Theorem 11.Suppose for all nodes the UNL quorum is set ton−⌊(n−1)/k⌋
for some integerk. XRP LCP cannot get stuck in a network consisting of a
single agreed-upon UNLXof size at leastkalong with an arbitrary number of
leaf validators.

Proof.For any leaf validatorPi,ni=|X|+ 1; sinceqi=|X|+ 1−⌊(|X|+ 1−
1)/k⌋=|X|+ 1−⌊|X|/k⌋ 6 |X|, by lemma 10 it suffices to show that complete
networks cannot get stuck.
Thus suppose there is a single agreed-upon UNLX. Suppose in some roundr
all validation messages are delivered quickly enough so that Byzantine account-
ability holds and every node sees every other node’s validations fromroundr.
Then the preferred branch algorithm will deterministically push all nodes onto
the most popular ledgerL. Thus in the next round all nodes will validate a child
ofL. If messages sent during deliberation are delivered synchronously, then all
nodes see the same proposals from round 1 and either all exit deliberation with
the same ledger (if some transaction set is shared with 80% of the nodes inX)
or else build their proposal for round 2 deterministically from the same propos-
als from round 1, so all nodes propose the same set of transactions in round 2,
and all nodes leave deliberation with the same set of transactions. Thus every
node submits a validation for the same ledger, and all nodes fully validate that
ledger.

## 5 Conclusion

We have given a detailed description and thorough analysis of the XRPLedger
Consensus Protocol, which is a protocol for reaching consensus without universal
agreement of network participants. Our work corrects prior analysis in [10, 1].
We show in theorem 8 that roughly>90% agreement on participants is needed
to ensure network safety. In the restricted case of a single expanding UNL with
leaves, theorem 11 shows we can always make forward progress during periods
when no nodes are faulty and network messages are delivered with bounded
delay. In the more general case with even minor disagreement of participants,
we cannot guarantee that the network makes forward progress.
It is an open question whether the sufficient overlap condition in theorem
8 can be improved by a more detailed consideration of the trust topology of
the network. A more complicated condition that does not simply takeinto
account pairwise overlaps but also the way in which messages flow indirectly
through the network might have potential for giving a more precisecondition for
guaranteeing safety. Likewise, we might be able to leverage the trust structure


to better explain cases when deliberation can fail, which in turn might allow a
more refined understanding on forward progress.
Although we have shown that XRP LCP is provably safe with the current
and near-future network structures, in an attempt to alleviate some of its short-
comings, in the sibling paper [6] we present an alternative consensus protocol
called Cobalt. Similar to XRP LCP, Cobalt can also be used in networks that
lack uniform agreement on participants or trust, but makes forward progress at
a steady rate in the presence of maximum tolerated Byzantine faults and arbi-
trary asynchrony. It only needs>60% overlap to match the XRP LCP safety
tolerances. Cobalt also has several other properties that make itsimpler to
analyze the health of networks in practice. For these reasons we believe Cobalt
represents an encouraging direction for even greater future decentralization of
the XRP network.

Acknowledgments. Thank you to Haoxing Du and Joseph McGee for col-
laborating on the early stages of this research. We also thank DavidSchwartz
and Stefan Thomas for providing useful discussions and guidance,and Rome
Reginelli for careful editing. We lastly thank all our colleagues at Ripple for
their support. This work was funded by Ripple.

## References

```
[1] Frederik Armknecht, Ghassan O. Karame, Avikarsha Mandal, Franck
Youssef, and Erik Zenner. Ripple: Overview and outlook. InTrust and
Trustworthy Computing: 8th International Conference, TRUST 2015, Pro-
ceedings, pages 163–180. Springer International Publishing, 2015. ISBN
978-3-319-22846-4. doi: 10.1007/978-3-319-22846-410.
```
```
[2] V. Buterin and V. Griffith. Casper the friendly finality gadget. ArXiv
e-prints, October 2017. URLhttps://arxiv.org/abs/1710.09437.
```
```
[3] Miguel Castro and Barbara Liskov. Practical Byzantine fault tolerance. In
Proceedings of the Third Symposium on Operating Systems Design and Im-
plementation, OSDI ’99, pages 173–186, Berkeley, CA, USA, 1999. USENIX
Association. ISBN 1-880446-39-1.
```
```
[4] Tushar Deepak Chandra and Sam Toueg. Unreliable failure de-
tectors for reliable distributed systems. J. ACM, 43(2):225–267,
March 1996. ISSN 0004-5411. doi: 10.1145/226643.226647. URL
http://doi.acm.org/10.1145/226643.226647.
```
```
[5] Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson. Impossibility
of distributed consensus with one faulty process. J. ACM, 32(2):374–382,
April 1985. ISSN 0004-5411. doi: 10.1145/3149.214121.
```
```
[6] Ethan MacBrough. Cobalt: BFT governance in open networks. ArXiv
e-prints, February 2018.
```

```
[7] Satoshi Nakamoto. Bitcoin: A peer-to-peer electronic cash system. 2009.
URLhttp://www.bitcoin.org/bitcoin.pdf.
```
```
[8] M. Pease, R. Shostak, and L. Lamport. Reaching agree-
ment in the presence of faults. J. ACM, 27(2):228–234, April
```
1980. ISSN 0004-5411. doi: 10.1145/322186.322188. URL
[http://doi.acm.org/10.1145/322186.322188.](http://doi.acm.org/10.1145/322186.322188.)

```
[9] Fred B. Schneider. Distributed systems (2nd ed.). chapter Replication
Management Using the State-machine Approach, pages 169–197.ACM
Press/Addison-Wesley Publishing Co., New York, NY, USA, 1993. ISBN
0-201-62427-3.
```
[10] David Schwartz, Noah Youngs, and Arthur Britto. The Ripple proto-
col consensus algorithm. Ripple Labs Inc White Paper, 2014. URL
https://ripple.com/files/ripple_consensus_whitepaper.pdf.

[11] Yonatan Sompolinsky and Aviv Zohar. Secure high-rate transaction pro-
cessing in bitcoin. InFinancial Cryptography and Data Security, pages
507–527, Berlin, Heidelberg, 2015. Springer Berlin Heidelberg. ISBN978-
3-662-47854-7.

[12] Stefan Thomas. How we are further decentralizing the XRP
ledger to bolster robustness for enterprise use, 2017. URL
https://ripple.com/insights/how-we-are-further-decentralizing-the-ripple-consensus-ledger-rcl-to-bolster-robustness-for-enterprise-use/.

## A Algorithms

In this appendix, we provide pseudo-code for the three components of Ripple
consensus described in section 3. Note that under the network model in sec-
tion 2, a message which isbroadcastby a nodePiisreceived by all nodes,
includingPiitself.


Algorithm 1Deliberation from the perspective ofPi
1:smax← 0 ⊲Track the largest validated ledger sequence number

```
2:functionStart(L)
3: L ̃←L, r← 0
4: T←pending transactions
5: props←{} ⊲ propsis a map from node to proposal
6: Initializepropswith previously received proposals forL ̃
7: broadcastPT,r,L,i ̃
8:end function
```
```
9:receivePT′,r′,L,jdo
10: ifPj∈UNLiandL ̃=Landr′> props[j].rthen
11: props[j] =PT′,r′,L,j
12: end if
13:end receive
```
```
14:functionUpdate() ⊲Called at a regular, protocol defined interval
15: ifL ̃ 6 =PreferredLedger()then
16: start(preferredLedger())
17: else
18: UpdatePosition()
19: ifCheckConsensus()then
20: L ̃←apply(T,L ̃)
21: if seq(L ̃)> smaxthen
22: broadcastVL,i ̃
23: smax←seq(L ̃)
24: end if
25: Start(L ̃)
26: end if
27: end if
28:end function
```

Algorithm 1Deliberation from the perspective ofPi(continued)

29:functionUpdatePosition()
30: Tall←

#### ⋃

P∈propsP.T ⊲Set of all proposed transactions
31: τ←threshold(r)ni
32: T←{x∈Tall:support(x)> τ} ⊲support is number of nodes
proposingx
33: r←r+ 1
34: broadcastPT,r,L,i ̃
35:end function

36:functionCheckConsensus()
37: na←|{P∈props:P.T=T}| ⊲Node positions agreeing with our posi-
tion
38: returnna≥qi
39:end function

Algorithm 2Validation from the perspective ofPi
1:vals={} ⊲ valsis a map fromLto the set of nodes that validatedL

```
2:receiveVL,jdo
3: ifPj∈UNLithen
4: vals[L]←vals[L]∪j
5: if|vals[L]|≥qiandseq(L)>seq(Lˆ) then
6: Lˆ←L
7: end if
8: end if
9:end receive
```

Algorithm 3Preferred branch from the perspective ofPi

```
1:lastV als={} ⊲ lastV alsis a map from trusted node to its most re-
cent validated ledger
2:receiveVL,jdo
3: ifPj∈UNLithen
4: lastV als[j]←L
5: end if
6:end receive
```
```
7:functionPreferredLedger( )
8: L←earliest common ancestor of ledgers inlastV als
9: done= False
10: while|children(L)|>0 and notdonedo
11: C←Sorted array ofchildren(L) by descreasingsuppbranch, break-
ing ties withφ
12: ∆←suppbranchC[0]
13: if|children(L)|> 1 then
14: ∆←∆−suppbranchC[1] +φ(C[0], C[1])
15: end if
16: if∆>uncommitted(seq(L) + 1)then
17: L←C[0]
18: else
19: done←True
20: end if
21: end while
22: ifL∈ancestors(L ̃)then
23: returnL ̃
24: else
25: returnL
26: end if
27:end function
```


