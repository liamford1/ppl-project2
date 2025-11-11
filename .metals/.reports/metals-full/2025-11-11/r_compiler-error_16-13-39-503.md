file://<WORKSPACE>/src/main/scala/edu/colorado/csci3155/project2/Interpreter.scala
### java.lang.IllegalArgumentException: Comparison method violates its general contract!

occurred in the presentation compiler.

presentation compiler configuration:


action parameters:
offset: 7160
uri: file://<WORKSPACE>/src/main/scala/edu/colorado/csci3155/project2/Interpreter.scala
text:
```scala
package edu.colorado.csci3155.project2

import java.awt.Polygon

object Interpreter {

    def binaryExprEval(expr: Expr, expr1: Expr, env: Environment)(fun: (Value, Value) => Value): Value = {
        val v1 = evalExpr(expr, env)
        val v2 = evalExpr(expr1, env)
        fun(v1, v2)
    }

    def evalExpr(e: Expr, env: Environment): Value = e match {
        case Const(d) => NumValue(d)
        case ConstBool(b) => BoolValue(b)
        case Ident(s) => env.lookup(s)
        /* TODO: Implement hline */ 
        case HLine(len_expr) => {
            val len = evalExpr(len_expr, env)
            len match {
                case NumValue(x) => {
                    val lst = List((-x/2.0, 0.0), (x/2.0, 0.0))
                    val poly = edu.colorado.csci3155.project2.Polygon(lst)
                    val canvas = new MyCanvas(List(poly))
                    FigValue(canvas)
                }
                case _ => throw new IllegalArgumentException("non-numeric value")
            }
        }
         /* TODO: Implement vline */ 
        case VLine(len_expr) => {
            val len = evalExpr(len_expr, env)
            len match {
                case NumValue(x) => {
                    val lst = List((0.0, -x/2.0), (0.0, x/2.0))
                    val poly = edu.colorado.csci3155.project2.Polygon(lst)
                    val canvas = new MyCanvas(List(poly))
                    FigValue(canvas)
                }
                case _ => throw new IllegalArgumentException("non-numeric value")
            }
        }
         /* TODO: Implement triangle*/ 
        case EquiTriangle(len_expr) => {
            val len = evalExpr(len_expr, env)
            len match {
                case NumValue(x) => {
                    val height = x * math.sqrt(3) / 2
                    val lst = List((-x/2, 0.0), (x/2, 0.0), (0.0, height))
                    val poly = edu.colorado.csci3155.project2.Polygon(lst)
                    val canvas = new MyCanvas(List(poly))
                    FigValue(canvas)
                }
                case _ => throw new IllegalArgumentException("non-numeric value")
            }
        }
         /* TODO: Implement rectangle */ 
        case Rectangle(len_expr) => {
            val len = evalExpr(len_expr, env)
            len match {
                case NumValue(x) => {
                    val lst = List((-x/2, -x/2), (x/2, -x/2), (x/2, x/2), (-x/2, x/2))
                    val poly = edu.colorado.csci3155.project2.Polygon(lst)
                    val canvas = new MyCanvas(List(poly))
                    FigValue(canvas)
                }
                case _ => throw new IllegalArgumentException("non-numeric value")
            }
        }
         /* TODO: Implement circle */ 
        case Circle(rad_expr) => {
            val rad = evalExpr(rad_expr, env)
            rad match {
                case NumValue(x) => {
                    val center = (0.0, 0.0)
                    val circle = MyCircle(center, x)
                    val canvas = new MyCanvas(List(circle))
                    FigValue(canvas)
                }
                case _ => throw new IllegalArgumentException("non-numeric value")
            }
        }

        // Figure operators 

        case Overlay(e1, e2) => {
            /* TODO: implement overlay of one figure on top of another */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case (FigValue(canvas_1), FigValue(canvas_2)) => {
                    val overlapped = canvas_1.overlap(canvas_2)
                    FigValue(overlapped)
                }
                case _ => throw new IllegalArgumentException("need 2 figures")
            }
        }

        case Rotate(e1, e2) => {
            /* TODO: Implement rotation of figure by an angle */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case (FigValue(canvas_1), NumValue(angle)) => {
                    val rotated = canvas_1.rotate(angle)
                    FigValue(rotated)
                }
                case _ => throw new IllegalArgumentException("need 2 args")
            }
        }

        case HConcat(e1, e2) => {
            /* TODO: Implement placeRight */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case (FigValue(canvas_1), FigValue(canvas_2)) => {
                    val right = canvas_1.placeRight(canvas_2)
                    FigValue(right)
                }
                case _ => throw new IllegalArgumentException("need 2 figures")
            }
        }
        case VConcat(e1, e2) => {
            /* TODO: Implement placeTop */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case (FigValue(canvas_1), FigValue(canvas_2)) => {
                    val top = canvas_1.placeTop(canvas_2)
                    FigValue(top)
                }
                case _ => throw new IllegalArgumentException("need 2 figures")
            }
        }

        case Scale(e1, e2) => {
            /* TODO: Implement scale */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case (FigValue(canvas), NumValue(scaler)) => {
                    val scaled = canvas.scale(scaler)
                    FigValue(scaled)
                }
                case _ => throw new IllegalArgumentException("need 2 args")
            }
        }

        case Translate(e1, e2) => {
             /* TODO: Implement translate */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case (FigValue(canvas), PairValue((NumValue(x), NumValue(y)))) => {
                    val translated = canvas.translate(x, y)
                    FigValue(translated)
                }
                case _ => throw new IllegalArgumentException("need 2 args")
            }
        }

        case ReflectX(e) => {
             /* TODO: Implement reflection about x axis */
            val v = evalExpr(e, env)
            v match {
                case FigValue(canvas) => {
                    val reflected = canvas.reflectX
                    FigValue(reflected)
                }
                case _ => throw new IllegalArgumentException("need a figure")
            }
        }
        case ReflectY(e) => {
            /* TODO: Implement reflection about y axis */
            val v = evalExpr(e, env)
            v match {
                case FigValue(canvas) => {
                    val reflected = canvas.reflectY
                    FigValue(reflected)
                }
                case _ => throw new IllegalArgumentException("need a figure")
            }
        }

        case Pair(e1, e2) => {
            /* TODO: Make a pair out of the values obtained by evaluating e1, e2 */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env@@)
            PairValue((v_1, v_2))
        } 
        case PairFirst(e) => {
            /* TODO: extract first component of a pair */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case PairValue((first, second)) => first
                case _ => throw new IllegalArgumentException("PairFirst needs pair")
            }
        } 
        case PairSecond(e) => {
            /* TODO: extract second component from a pair */
            val v_1 = evalExpr(e1, env)
            val v_2 = evalExpr(e2, env)
            (v_1, v_2) match {
                case PairValue((first, second)) => second
                case _ => throw new IllegalArgumentException("PairFirst needs pair")
            }
        } 


        case Plus (e1, e2) => binaryExprEval(e1, e2, env) (ValueOps.plus)
        case Minus (e1, e2) => binaryExprEval(e1, e2, env) (ValueOps.minus)
        case Mult(e1, e2) => binaryExprEval(e1, e2, env) (ValueOps.mult)
        case Div(e1, e2) => binaryExprEval(e1, e2, env)(ValueOps.div)
        case Sine(e1) => {
            val v = evalExpr(e1, env) 
            v match {
                case NumValue(f) => NumValue(math.sin(f))
                case _ => throw new IllegalArgumentException("cannot compute sine of non-numeric value")
            }
        }
        case Cosine(e1) => {
            val v = evalExpr(e1, env) 
            v match {
                case NumValue(f) => NumValue(math.cos(f))
                case _ => throw new IllegalArgumentException("cannot compute sine of non-numeric value")
            }
        }
        case Geq(e1, e2) => binaryExprEval(e1, e2, env) (ValueOps.geq)
        case Gt(e1, e2) => binaryExprEval(e1, e2, env) (ValueOps.gt)
        case Eq(e1, e2) => binaryExprEval(e1, e2, env) (ValueOps.equal)
        case Neq(e1, e2) => binaryExprEval(e1, e2, env) (ValueOps.notEqual)
        case And(e1, e2) => {
            val v1 = evalExpr(e1, env)
            v1 match {
                case BoolValue(true) => {
                    val v2 = evalExpr(e2, env)
                    v2 match {
                        case BoolValue(_) => v2
                        case _ => throw new IllegalArgumentException("And applied to a non-Boolean value")
                    }
                }
                case BoolValue(false) => BoolValue(false)
                case _ => throw new IllegalArgumentException("And applied to a non-boolean value")
            }
        }

        case Or(e1, e2) => {
            val v1 = evalExpr(e1, env)
            v1 match {
                case BoolValue(true) => BoolValue(true)
                case BoolValue(false) => {
                    val v2 = evalExpr(e2, env)
                    v2 match {
                        case BoolValue(_) => v2
                        case _ => throw new IllegalArgumentException("Or Applied to a non-Boolean value")
                    }
                }
                case _ => throw new IllegalArgumentException("Or Applied to a non-Boolean Value")
            }
        }

        case Not(e) => {
            val v = evalExpr(e, env)
            v match {
                case BoolValue(b) => BoolValue(!b)
                case _ => throw new IllegalArgumentException("Not applied to a non-Boolean Value")
            }
        }

        case IfThenElse(e, e1, e2) => {
            val v = evalExpr(e, env)
            v match {
                case BoolValue(true) => evalExpr(e1, env)
                case BoolValue(false) => evalExpr(e2,env)
                case _ => throw new IllegalArgumentException("If then else condition is not a Boolean value")
            }
        }


        case Let(x, e1, e2) => {
            val v1 = evalExpr(e1, env)
            val env2 = Extend(x, v1, env)
            evalExpr(e2, env2)
        }

        case FunDef(x, e) => Closure(x, e, env)
        case LetRec(f, x, e1, e2) => {
            val env2 = ExtendREC(f, x, e1, env)
            evalExpr(e2, env2)
        }
        case FunCall(fCall, arg) => {
            val v1 = evalExpr(fCall, env)
            v1 match {
                case Closure(x, fBody, cachedEnv) => {
                    val v2 = evalExpr(arg, env)
                    val env3 = Extend(x, v2, cachedEnv)
                    evalExpr(fBody, env3)
                }
                case _ => throw new IllegalArgumentException("Function call expression does not evaluate to a closure.")
            }
        }
    }

    def evalProgram(p: Program): Value = p match {
        case TopLevel(e) => evalExpr(e, EmptyEnvironment)
    }

}


```



#### Error stacktrace:

```
java.base/java.util.TimSort.mergeLo(TimSort.java:781)
	java.base/java.util.TimSort.mergeAt(TimSort.java:518)
	java.base/java.util.TimSort.mergeCollapse(TimSort.java:448)
	java.base/java.util.TimSort.sort(TimSort.java:245)
	java.base/java.util.Arrays.sort(Arrays.java:1230)
	scala.collection.SeqOps.sorted(Seq.scala:728)
	scala.collection.SeqOps.sorted$(Seq.scala:719)
	scala.collection.immutable.List.scala$collection$immutable$StrictOptimizedSeqOps$$super$sorted(List.scala:79)
	scala.collection.immutable.StrictOptimizedSeqOps.sorted(StrictOptimizedSeqOps.scala:82)
	scala.collection.immutable.StrictOptimizedSeqOps.sorted$(StrictOptimizedSeqOps.scala:82)
	scala.collection.immutable.List.sorted(List.scala:79)
	dotty.tools.pc.completions.Completions.completions(Completions.scala:145)
	dotty.tools.pc.completions.CompletionProvider.completions(CompletionProvider.scala:139)
	dotty.tools.pc.ScalaPresentationCompiler.complete$$anonfun$1(ScalaPresentationCompiler.scala:150)
```
#### Short summary: 

java.lang.IllegalArgumentException: Comparison method violates its general contract!