Welcome to the kue-jm wiki!

The `Kue-jm` highly relies on the [kue](https://github.com/Automattic/kue), the following high level sequence diagram is how kue handle the jobs with redis.

[[images/kue.png]]


<details> 
  <summary>Raw diagram code for kue</summary>

```
note over client: setup hanlder
client->queue: process
queue->Worker: new
Worker-->queue: worker
queue->Worker: start
Worker->Worker: getJob
Worker->redis_client: blpop(getKey('<jt>:jobs'))
note over Worker: if no job got, call start with nextTick
Worker->redis_client: zpop(getKey('jobs:<jt>:inactive'))
redis_client-->Worker: job id
Worker->Job: get('inactive job id')
Worker->Worker: process with job
Worker->Job: active
Job->Job: state
Job->redis_client: zadd(getKey('jobs:<state>'), ttl/priority, zid)
Job->redis_client: zadd(getKey('jobs:<jt>:<state>'))
Job-->Worker: acitved
Worker->client: hanlder
client-->Worker: err,res
Worker->Job: complete
queue->queue: setupTimers
queue->queue: checkJobPromotion
queue->queue: checkActiveJobTtl
queue-->client:
note over client: add job
client->queue: create
queue-->client: job
client->Job: save
Job->redis_client: incr(getKey('ids'))
redis_client-->Job: increased id
Job->redis_client: createFIFO
redis_client-->Job: zid
Job->Job: subscribe
Job->redis_client: sadd(getKey('job:types'))
Job->Job: update
Job->redis_client: zadd(getKey('jobs'))
Job->Job: state (`inactive`)
Job->redis_client: zadd(getKey('jobs:<state>'), ttl/priority, zid)
Job->redis_client: zadd(getKey('jobs:<jt>:<state>'))
Job->redis_client: lpush(getKey('<jt>:jobs'), 1)
Job-->client: ok
```
</details>

## The keys in redis

|key |type | description|
|-----|-----|------|
| {q}:ids | string | the job id counter
| {q}:job:types | set | all job types
| {q}:jobs | zset | all zid(internal id in special format) with score(priority)
| {q}:\<jt\>:jobs | list | jt is the job type, all jobs under a certain job type
| {q}:job:\<jt\>:inactive | zset | inactive jobs of a certain job type
| {q}:jobs:inactive | zset | all inactive jobs
| {q}:job:\<job-id\> | hash | the job detail
